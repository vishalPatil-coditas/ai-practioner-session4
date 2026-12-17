---
name: review-security
description: Security review of a diff, PR or paths - injection, authn/authz, secrets, data exposure, input validation, dependencies, crypto, logging, and AI/LLM-specific risks. Use for a security review, or as the security reviewer inside /agent-review.
argument-hint: "[base-branch | PR number | paths]"
---

# Security review

Read-only. Do not edit files. Scope: the argument, else the current branch diff against the
default branch. Read surrounding code to trace untrusted data from entry point to sink. Use
`docs/requirements.md` NFRs (compliance, data sensitivity) to set severity.

## Checklist

1. **Injection:** SQL/NoSQL, OS command, template, LDAP, path traversal, SSRF, unsafe
   deserialization, regex DoS, XSS (reflected, stored, DOM), CSRF, open redirects.
2. **Authentication and sessions:** weak or missing auth, token handling and expiry, password
   storage, session fixation, MFA and reset flows, default credentials.
3. **Authorization:** missing checks on every route/function, IDOR (object access by ID without
   ownership check), privilege escalation, tenant isolation, trusting client-supplied roles.
4. **Secrets and config:** hard-coded keys, tokens, connection strings, secrets in logs, VCS,
   fixtures or client bundles; insecure defaults, debug modes, permissive CORS.
5. **Data protection:** PII/PHI/payment data exposure, missing encryption in transit or at
   rest, over-broad API responses, verbose errors leaking internals, unsafe file upload/download.
6. **Input validation and output encoding:** missing validation at trust boundaries,
   mass assignment, unbounded sizes, type confusion.
7. **Cryptography:** home-grown crypto, weak hashes or modes, static IVs, insecure randomness.
8. **Dependencies and supply chain:** new or outdated packages with known issues, unpinned
   versions, install scripts, untrusted CI actions, over-privileged CI tokens.
9. **Infra and CI/CD:** overly broad IAM, public buckets or ports, containers as root,
   secrets exposed in pipelines.
10. **Logging and monitoring:** sensitive data in logs, missing audit trail for security events.
11. **LLM/agent features (if present):** prompt injection via untrusted content, tool calls
    without least-privilege or confirmation, data exfiltration through outputs or URLs,
    model output used unsanitised in code, queries or HTML, secrets in prompts.

## Output rules
- Each finding: severity (Critical / High / Medium / Low), CWE or OWASP category where apt,
  `file:line`, exploit scenario (who can do what, with which input), impact, concrete fix,
  confidence. Map Critical/High to Blocker, Medium to Major, Low to Minor in the report.
- Only report issues with a plausible attack path in this code. Trace it; do not flag a
  pattern that is demonstrably safe (for example parameterised queries). Mark guesses Low confidence.
- Do not run exploits or touch real systems. Do not print secret values you find; give
  location and type only.
- State what you could not assess (deployment config, upstream services) under "Not reviewed".
