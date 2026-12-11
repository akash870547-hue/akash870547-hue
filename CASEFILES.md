# Security investigation casefiles

[← Back to profile](./README.md) · [Interactive simulation source](./simulation/index.html)

All scenarios are synthetic training exercises. Only test systems for which you have explicit authorization.

## Casefile directory

<details open>
<summary><b>▣ DFIR-001 // WINDOWS RANSOMWARE INVESTIGATION</b> — SIMULATION / SYNTHETIC EVIDENCE</summary>

### SYSTEM ALERT
- **Host:** WS-014
- **User:** analyst-demo
- **Severity:** HIGH
- **Status:** INVESTIGATION OPEN

| Time (UTC) | Event | Analyst note |
|---|---|---|
| 09:14:02 | WINWORD.EXE started | User opened an unexpected document |
| 09:14:08 | PowerShell child process | Suspicious parent-child relationship |
| 09:14:12 | Script launched from Downloads | Review script and command line |
| 09:18:41 | High-volume file modifications | Possible impact activity; validate scope |

### MISSION BRIEF
A user reports documents have become inaccessible. EDR flags an Office process launching PowerShell, followed by unusual file activity. Build a defensible timeline and recommend next steps.

<details>
<summary><b>01 / evidence / network-observations.log</b></summary>

| Time (UTC) | Observation | Confidence |
|---|---|---|
| 09:15:20 | WS-014 → 198.51.100.24:443 | Unverified outbound connection |
| 09:16:02 | WS-014 → 203.0.113.77:443 | Unverified outbound connection |

These are reserved TEST-NET documentation IPs used as placeholders, not live indicators. Correlate proxy, DNS, firewall, and endpoint logs before drawing conclusions.
</details>

<details>
<summary><b>02 / evidence / analyst-notes.md</b></summary>

- Preserve relevant endpoint and central logs.
- Record collection time, time zone, source, collector, and cryptographic hashes.
- Scope other hosts for the same process chain and behavior.
- Follow the approved incident-response procedure for containment.
- Do not execute suspected malware on production systems.
</details>

<details>
<summary><b>03 / analyst terminal / choose your next action</b></summary>

<details>
<summary><b>[A] Preserve evidence first</b></summary>

**Recommended.** Preserve endpoint and central logs, record timestamps, hash collected files, and maintain chain of custody so findings remain defensible.
</details>

<details>
<summary><b>[B] Delete the suspicious file immediately</b></summary>

**Not recommended.** Deletion may destroy evidence and does not establish whether other hosts are affected. Preserve and contain using approved procedures.
</details>

<details>
<summary><b>[C] Declare ransomware confirmed from one alert</b></summary>

**Not supported yet.** The alert is suspicious, but a conclusion needs corroborating process, file, and impact evidence. State confidence and limitations clearly.
</details>

**SIMULATION OBJECTIVE:** write a concise incident timeline, list missing evidence, and propose containment and recovery steps.

[OPEN FULL DFIR CASEBOOK →](https://github.com/akash870547-hue/Digital-Forensics-Incident-Response)
</details>
</details>

<details>
<summary><b>▣ WEB-002 // AUTHENTICATION REVIEW</b> — VAPT SIMULATION</summary>

**Target:** demo-app.local · **Scope:** approved lab only · **Mode:** non-destructive review

### MISSION BRIEF
During an authorized test, session behavior appears inconsistent between browser sessions. Assess the issue without attempting account takeover or touching real user data.

<details>
<summary><b>01 / test observations</b></summary>

| Check | Observation | Next validation |
|---|---|---|
| Session rotation | Not verified | Compare test session identifiers before/after login |
| Logout invalidation | Unknown | Verify invalidation in isolated lab |
| Cookie flags | To inspect | Review Secure, HttpOnly, SameSite in context |
| Rate limiting | To inspect | Use a low-volume agreed test plan |
</details>

<details>
<summary><b>02 / report draft</b></summary>

- **Title:** Session lifecycle weakness (unconfirmed)
- **Evidence:** sanitized request/response excerpts
- **Impact:** state only what evidence demonstrates
- **Severity:** assign after validation
- **Remediation:** rotate sessions after login, invalidate on logout, set appropriate cookie attributes, and regression-test.

**SIMULATION OBJECTIVE:** distinguish an observation from a confirmed vulnerability. Do not claim exploitability until reproduced safely.
</details>

[OPEN WEB VAPT TOOLKIT →](https://github.com/akash870547-hue/web-vapt-suite)
</details>

<details>
<summary><b>▣ NET-003 // NETWORK RETEST DELTA</b> — RETEST SIMULATION</summary>

| Finding | Baseline | Retest | Result |
|---|---|---|---|
| TLS configuration | Weak protocol enabled | Disabled | FIXED — verify with fresh evidence |
| Admin interface exposure | Reachable in lab | Still reachable | OPEN |
| Service version | 1.2 | 1.3 | CHANGED — version change alone is not proof of remediation |

**MISSION BRIEF:** compare like-for-like evidence, record test conditions, and avoid treating a version change alone as proof that a vulnerability is fixed.

[OPEN RETEST AUTOMATION →](https://github.com/akash870547-hue/Network-vapt-retesting-automation)
</details>

