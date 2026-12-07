---
name: secure-code-review
description: Review source code and configuration for security weaknesses, explain realistic impact, and recommend fixes. Use for code or repository security reviews; this skill does not scan live systems.
---

# Secure Code Review

Review the user's authorized source code and configuration to identify defensible security findings, explain how they could affect the system, and recommend practical remediations. Apply this across different languages and projects; do not assume one product or hosting provider.

## Workflow

1. **Set the code scope.** Use the repository or directories the user named. Read applicable `AGENTS.md`, architecture notes, entry points, dependency manifests, and deployment configuration. Do not expand to unrelated repositories.
2. **Map the system.** Identify components, trust boundaries, sensitive data, public entry points, authentication, authorization, storage, integrations, and deployment path. Record unknown runtime configuration as unknown, not as a finding.
3. **Trace security-sensitive flows.** Follow untrusted data from input to use and output. Review, where relevant:
   - authentication, session/token lifecycle, password recovery, MFA, and rate limits;
   - authorization at both endpoint and resource level, ownership checks, and role changes;
   - injection, output encoding, rich text, templates, deserialization, and query construction;
   - file uploads/downloads, path handling, content type, size limits, and storage exposure;
   - outbound requests and SSRF boundaries, CORS, CSRF, redirects, and security headers;
   - secrets, cryptography, logging, error responses, privacy, and data retention;
   - dependency versions, container privileges, network exposure, CI/CD permissions, and production configuration.
4. **Consider relevant threat scenarios.** For each applicable area, describe the high-level attack path, prerequisites, likely impact, defensive controls, and observable evidence. Cover abuse of authentication, resource exhaustion, phishing-resistant account flows, ransomware resilience, data exfiltration boundaries, persistence/evasion indicators, and Wi-Fi/IoT configuration only where the repository contains relevant code or configuration. Clearly label topics that cannot be established from source alone.
5. **Prove each finding from code.** Cite the exact file and line(s). Explain the preconditions, reachable path, likely impact, and why existing controls do not prevent it. Distinguish confirmed defects from hypotheses requiring runtime/configuration verification. Do not infer a production setting from an example file.
6. **Prioritize and remediate.** Sort findings by practical risk, not by scanner score alone. Give the smallest suitable fix and a concrete way to validate it. Mention useful defensive patterns already present when they materially reduce risk.
7. **Protect sensitive material.** Never print secret values, tokens, private keys, passwords, or personal data found during review. Refer to the file/key name and advise rotation if a live secret appears committed.

## Threat concepts in a defensive review

These topics are in scope as code/configuration review and impact analysis. Explain concepts and structures clearly enough to support defense; do not build or run the offensive capability.

- **Credential attacks:** inspect password storage, MFA, reset flows, lockout/rate limits, session revocation, and logs. Do not guess credentials or automate login attempts.
- **Resource exhaustion:** inspect request/body limits, expensive operations, queues, timeouts, quotas, and backpressure. Do not generate load or denial-of-service traffic.
- **Phishing and account compromise:** inspect email/reset links, OAuth/OIDC validation, origin checks, session handling, and user-facing security controls. Do not send deceptive messages or collect credentials.
- **Ransomware and destructive malware:** inspect least privilege, backup separation, restore procedures, upload handling, and write permissions. Do not create malware, encrypt files, or alter production data.
- **Data exfiltration:** inspect access controls, outbound network rules, exports, logging, and secret exposure. Do not collect or transmit real data.
- **Persistence and evasion:** review deployment integrity, auditability, dependency/supply-chain controls, and defensive telemetry. Do not implement stealth, bypass, or persistence mechanisms.
- **Wi-Fi and IoT:** review supplied router/device configuration, update practices, default credential policy, segmentation, and management exposure. Source review cannot discover nearby networks or connected devices; report that as requiring a separately scoped local assessment.
- **Exploitability:** explain source-to-sink flow, trust boundaries, prerequisites, and consequences. Keep any proof limited to code reasoning or a synthetic local/staging plan; never target a live system from this skill.

## Default boundaries

- This is a source review. Do not send requests to deployed systems, run exploit payloads against live targets, scan ports/networks, attempt logins, or modify cloud/provider settings as part of this skill.
- Do not run tests, build scripts, application code, migrations, containers, or install dependencies unless the user asks for that verification. Static reading and repository search are the default.
- Do not create exploit tooling, malware, credential collection, persistence, evasion, denial-of-service, or destructive proof-of-concept code. Explain attack mechanics only as needed to make defensive impact understandable.
- If a finding needs active validation, describe a safe local/staging verification plan with synthetic data and explicit scope; do not perform it automatically.
- Treat scanner results as leads, not proof. Verify reachability and context in the source before reporting.

## Finding format

For each finding, provide:

- **Severity and title** (Critical/High/Medium/Low/Informational).
- **Evidence:** absolute file path and exact line number(s).
- **What happens:** concise failure mechanism and preconditions.
- **Impact:** realistic consequence to confidentiality, integrity, or availability.
- **Fix:** concrete code/configuration direction.
- **Validation:** a safe test or review step; do not run it unless requested.
- **Confidence:** confirmed, likely, or needs runtime/configuration confirmation.

Start with a short scope/architecture summary. Separate confirmed findings from follow-up questions. If no actionable issue is confirmed, say so and list important areas that remain unverified.
