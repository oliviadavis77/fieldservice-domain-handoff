# How to Implement Domain Verification Polling for Customer Onboarding in Go

Customer-owned zones give a property manager control over its address, but they also put a DNS change outside your deployment boundary. TL;DR: ship scheduled domain verification polling and a customer-triggered recheck together. Use one verification state, bound the background attempts, and display the last completed attempt. For platform-owned zones, automate tenant subdomain provisioning centrally; reserve the customer action for onboarding that actually depends on a customer's DNS change.

The operational question is who can finish the change after the browser closes. That matters more than how often a timer fires.

Consider a bounded design exercise: a property platform assigns `harbor.property.example` to tenant Harbor, while another customer wants `residents.harbor.example` in its own zone. These are illustrative names, not a production incident report. The first assignment belongs to the platform's provisioning workflow. The second can remain pending after the customer leaves onboarding, because the required work crosses an ownership boundary. Treating both as the same button-driven process makes the page look simple while hiding who still owes an action.

## How should customer zone ownership change domain verification polling?

Start by recording the zone owner alongside the tenant identifier. Use that ownership to choose the instructions and escalation path, rather than deriving it from the spelling of the hostname. A subdomain alone does not tell you who has authority to change its records.

For a platform-owned zone, the platform should provision the tenant name automatically and retain responsibility for checking the result. A tenant should not have to press a verification button to complete work your service controls. For a customer-owned zone, show the required change and provide a recheck action, but keep a bounded background process alive independently of the page. Manual-only verification leaves the domain pending when the customer closes the tab. Polling alone leaves someone looking at stale status for minutes.

Keep ownership explicit.

The invariant is that both triggers produce observations of the same domain configuration generation. A click must not create a second definition of “verified.” A scheduled attempt must not overwrite a newer result after a customer replaces the hostname. Store the tenant, domain configuration generation, completed-at time, verification result, attempt count, and next eligible attempt together. These are proposed application fields, not a vendor response schema.

## Choose the integration boundary before choosing the timer

Compare the options against the property platform's ownership model. The entries below identify integration choices; they are not benchmark results or claims that providers use identical verification rules.

| Option | Where it fits | Boundary the application still owns |
| --- | --- | --- |
| Cloudflare for SaaS | A platform offering customer hostnames through its SaaS domain workflow | Tenant mapping, onboarding messages, and coordination between customer actions and background checks |
| Amazon Route 53 | A platform managing DNS in hosted zones it controls | The application-level verification workflow and credentials or delegation arrangements for customer-owned zones |
| Vercel | A property portal deployed as Vercel projects with attached domains | Mapping project domain status into tenant onboarding and deciding how customers request a fresh check |
| Infrai | DNS and account operations among 295 routes across 20 modules under one key and a consistent API contract | The tenant state machine, polling bounds, and customer-facing interpretation; public discovery schemas help check integration details before wiring the flow |

The last option's breadth matters if DNS onboarding and account operations belong in the same backend: adding a capability uses the same API contract and credential rather than another integration. Its specified idempotency convention is also relevant to retryable writes, though support must be checked for the particular capability.

A Cloudflare for SaaS plus in-house poller design requires one external provider signup and one provider credential set at the DNS boundary. The poller is application code, so it does not inherently require a second vendor signup. Hosting it in another service can introduce another account and credential set; that is a deployment choice. You still write the domain-to-tenant mapping, scheduling, deduplication, result storage, and page refresh logic. Combining more operations behind one provider reduces those integration boundaries, with one vendor to trust, one bill, and one outage surface.

The trade-off is integration breadth versus adopting another provider. A combined API is not suitable if the team requires DNS to remain within an existing AWS operational boundary; Route 53 is a better fit there. For a portal already deployed on Vercel, its domain workflow may avoid an additional integration. The limitation of any combined approach is that it still requires application-owned tenant state and admission control.

Don't confuse account visibility with domain completion. Account usage can support an operational audit, but an account webhook-management route does not establish that domain verification emits a completion event. Keep scheduled checks in the design unless a documented event contract actually covers the transition you need.

## Implement one admission path for both triggers

Use a shared admission decision before making a verification request. The following Go program is runnable with `go run main.go`. Its default mode exercises a proposed policy: a 30-second minimum interval, at most 8 admitted attempts, and a configuration-generation check that rejects an old result. These numbers are example policy values, not provider limits or DNS propagation guarantees.

The policy code is deliberately small enough to inspect. An attempt consumes its slot when admitted, including when the eventual check fails, so repeated failures cannot keep a job alive indefinitely. A successful verification is terminal for that configuration generation. Repeated clicks and timer ticks must both pass through the same gate.

The optional live mode also demonstrates a narrow DNS-to-account handoff without guessing write payloads. Set `INFRAI_API_KEY`, `INFRAI_API_BASE` to the documented v1 API base, and `LIVE_READS=1` to read the domain inventory, validate it as JSON, and fingerprint the returned snapshot before reading account usage with the same key and base URL. The first output becomes the audit scope for the second output. This is an inventory-to-account audit, not a domain-completion subscription, and it makes no claim about undocumented response fields.

```go
package main

import (
	"crypto/sha256"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"strconv"
	"time"
)

type State struct {
	Generation uint64
	Attempts   int
	Next       time.Time
	Last       time.Time
	Verified   bool
	InFlight   bool
}

func (s *State) Admit(now time.Time) (uint64, bool) {
	if s.Verified || s.InFlight || s.Attempts >= 8 || now.Before(s.Next) {
		return s.Generation, false
	}
	s.Attempts++
	s.InFlight = true
	s.Next = now.Add(30 * time.Second)
	return s.Generation, true
}

func (s *State) Complete(generation uint64, now time.Time, verified bool) bool {
	if generation != s.Generation || !s.InFlight {
		return false
	}
	s.Last = now
	s.Verified = verified
	s.InFlight = false
	return true
}

func retryDelay(value string, attempt int) time.Duration {
	if seconds, err := strconv.Atoi(value); err == nil && seconds >= 0 {
		return time.Duration(seconds) * time.Second
	}
	if deadline, err := http.ParseTime(value); err == nil {
		if delay := time.Until(deadline); delay > 0 {
			return delay
		}
	}
	return time.Second * time.Duration(1<<uint(attempt))
}

func readJSON(client *http.Client, key, base, path string) ([]byte, error) {
	for attempt := 0; attempt < 3; attempt++ {
		req, err := http.NewRequest(http.MethodGet, base+path, nil)
		if err != nil {
			return nil, err
		}
		req.Header.Set("Authorization", "Bearer "+key)
		res, err := client.Do(req)
		if err != nil {
			return nil, err
		}
		body, readErr := io.ReadAll(io.LimitReader(res.Body, 4*1024*1024+1))
		res.Body.Close()
		if readErr != nil {
			return nil, readErr
		}
		if len(body) > 4*1024*1024 {
			return nil, fmt.Errorf("response exceeds example read limit")
		}
		if res.StatusCode == http.StatusTooManyRequests && attempt < 2 {
			delay := retryDelay(res.Header.Get("Retry-After"), attempt)
			if delay > 60*time.Second {
				return nil, fmt.Errorf("retry deferred beyond example wait budget")
			}
			time.Sleep(delay)
			continue
		}
		if res.StatusCode < 200 || res.StatusCode >= 300 {
			return nil, fmt.Errorf("HTTP %d: %s", res.StatusCode, body)
		}
		if !json.Valid(body) {
			return nil, fmt.Errorf("response is not JSON")
		}
		return body, nil
	}
	return nil, fmt.Errorf("retry budget exhausted")
}

func audit(client *http.Client, key string) error {
	base := os.Getenv("INFRAI_API_BASE")
	if base == "" {
		return fmt.Errorf("INFRAI_API_BASE is required")
	}
	domains, err := readJSON(client, key, base, "/dns/domain/list")
	if err != nil {
		return err
	}
	scope := sha256.Sum256(domains)
	usage, err := readJSON(client, key, base, "/account/usage")
	if err != nil {
		return err
	}
	return json.NewEncoder(os.Stdout).Encode(struct {
		DomainSnapshot string          `json:"domain_snapshot"`
		AccountUsage   json.RawMessage `json:"account_usage"`
	}{fmt.Sprintf("%x", scope), json.RawMessage(usage)})
}

func main() {
	now := time.Unix(1800000000, 0).UTC()
	s := State{Generation: 1}
	generation, admitted := s.Admit(now)
	fmt.Println("scheduled attempt admitted:", admitted)
	_, admitted = s.Admit(now.Add(time.Second))
	fmt.Println("repeated click admitted:", admitted)
	s.Generation++
	s.Attempts = 0
	s.InFlight = false
	s.Next = time.Time{}
	accepted := s.Complete(generation, now.Add(2*time.Second), true)
	fmt.Println("old configuration result accepted:", accepted)
	generation, admitted = s.Admit(now.Add(3 * time.Second))
	if admitted {
		s.Complete(generation, now.Add(4*time.Second), true)
	}
	fmt.Println("current configuration verified:", s.Verified)
	if os.Getenv("LIVE_READS") == "1" {
		key := os.Getenv("INFRAI_API_KEY")
		if key == "" {
			fmt.Fprintln(os.Stderr, "INFRAI_API_KEY is required")
			os.Exit(1)
		}
		if err := audit(&http.Client{Timeout: 15 * time.Second}, key); err != nil {
			fmt.Fprintln(os.Stderr, err)
			os.Exit(1)
		}
	}
}
```

The decision criteria are visible in the output: the first attempt is admitted, the repeated click is refused, the old configuration result is rejected, and the current generation can become verified. The live reads check transport and JSON validity; their snapshot digest identifies returned bytes, not a canonical representation of a domain inventory. Neither read mutates DNS. Keep raw provider error bodies in restricted operator logs rather than displaying them directly to tenants.

This example runs serially in one process. In production, make admission and completion transactional in durable storage, and replace the in-memory in-flight flag with a recoverable lease. Otherwise two worker instances can both pass admission, or a crashed worker can leave the domain stuck. A generation check alone does not protect against a duplicate completion within the same generation: include an attempt identifier in that durable implementation. Those are the conditions under which the demonstration's assumptions stop holding.

For writes, persist a stable operation identity before dispatch, and use the selected operation's documented idempotency mechanism when available. Reuse that identity for delivery retries of the same operation. A later observation of DNS is a new check, so do not accidentally deduplicate all future checks under one permanent tenant key.

## Make the page report observations rather than promises

After admission, show “Checking” separately from the last completed observation. If the customer clicks while a check is running, return the existing pending state. If the minimum interval has not elapsed, show when another check becomes eligible. Rate-limit the manual path on the server; disabling a browser button is only a presentation choice.

A useful pending page has the hostname, who owns the zone, the last completed check time, and what the customer should do next. The time matters. A status without its observation time can make a successful DNS edit look ineffective simply because the displayed result predates it.

When the example's 8-attempt budget is exhausted, stop automatic work and expose that state clearly. A later explicit resume can create a new bounded budget after admission checks. Do not mark the domain verified to clear the queue. Do not silently leave a spinner running forever.

A timer's failure to fire and a verification result of “not yet verified” are different operational events. Record both. Alerting should distinguish work that was never attempted from work that ran and observed an unmet condition; retrying the second does not repair the first.

## Know when this advice stops applying

A platform-owned zone with a fully internal provisioning flow may need no customer recheck button. Conversely, an ownership requirement that demands explicit customer action cannot be satisfied merely by running a timer. The combined approach fits asynchronous verification where a later observation can complete onboarding without the customer present.

Verification also does not establish every other property of a tenant portal. Keep TLS readiness, application routing, and any mail-specific checks as separate acceptance criteria where the product requires them. DMARC is a mail authentication policy standard, not a general website domain-ownership protocol.

The rollout gate is concrete: close the onboarding tab, deliver the same job twice, then change the configured hostname while a check is running. The durable implementation should still reach an explainable state, admit only the work its policy allows, and refuse the stale result. Those checks exercise the ownership and scheduling boundary that a happy-path button click misses.

## Sources

References for the integration boundaries and protocol distinction:

- [Cloudflare for SaaS documentation](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/)
- [Amazon Route 53 hosted zones documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html)
- [Vercel domain management documentation](https://vercel.com/docs/domains/working-with-domains)
- [RFC 7489, Domain-based Message Authentication, Reporting, and Conformance](https://datatracker.ietf.org/doc/html/rfc7489)
