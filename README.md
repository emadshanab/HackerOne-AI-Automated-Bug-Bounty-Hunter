Project: HackerOne AI Automated Bug Bounty Hunter.

curl -sS -G "https://api.hackerone.com/v1/hackers/programs" \
  -u "${H1_USERNAME}:${H1_API_TOKEN}" \
  -H "Accept: application/json" \
  --data-urlencode "page[number]=1" \
  --data-urlencode "page[size]=100"

use my hackerone email to register accounts and add it into header if the program policy requires.
Username@wearehackerone.com

1. Main Objective

Build a fully automated HackerOne bug bounty hunting platform using the official HackerOne API.

The platform must:

Retrieve all accessible public bug bounty programs.
Retrieve private programs for which the authenticated researcher has an active invitation or authorization.
Retrieve program details, policies, assets, and complete scopes.
Automatically organize and prioritize targets.
Perform deep security testing focused on High and Critical vulnerabilities.
Use multiple specialized AI agents for discovery, verification, and impact assessment.
Produce detailed, reproducible vulnerability reports.

2. HackerOne API Integration

Use the official HackerOne API and authenticated API credentials.

Implement:

API authentication and secure credential storage.
Public program discovery.
Authorized private program discovery.
Program pagination and complete result retrieval.
Program details and policy retrieval.
Structured scope extraction.
In-scope and out-of-scope asset classification.
Program reward and severity information.
Program status and eligibility checks.
API error handling, retries, and rate-limit management.

IMPORTANT:

Retrieve public programs that are currently accepting submissions.
Retrieve private programs only when the authenticated researcher has access.
Never attempt to bypass private-program invitations or access restrictions.
Never assume that a discovered company domain is in scope.
Use the exact scope and exclusions published by each program.

3. Scope Management Engine

For every program, create a separate scope configuration.

Store:

Program ID and name.
Program policy.
In-scope domains.
In-scope URLs.
Wildcard domains.
IP ranges.
Mobile applications.
API endpoints.
Out-of-scope assets.
Testing restrictions.
Rate limits.
Prohibited vulnerability classes.
Account creation restrictions.
Reward information.

Before every active test, verify that the target belongs to the correct program scope.

Maintain a strict scope enforcement engine that blocks unauthorized targets and redirects.

4. Asset Discovery and Endpoint Collection

For authorized in-scope assets:

Enumerate subdomains.
Identify live hosts.
Discover web applications.
Identify technologies and frameworks.
Discover API endpoints.
Extract JavaScript files and API references.
Discover parameters and input vectors.
Identify authentication endpoints.
Identify hidden directories and accessible routes.
Map application functionality.
Identify third-party services explicitly included in scope.

Use passive OSINT first. Active discovery must respect program policies and rate limits.

Do not automatically add discovered third-party domains to scope.

5. Multi-Agent Architecture

Run multiple specialized agents concurrently.

Agent 1 — Reconnaissance

Discover and map authorized assets, URLs, endpoints, technologies, and parameters.

Agent 2 — Authentication Testing

Investigate authentication weaknesses, session handling, authorization, and account security.

Agent 3 — OWASP Testing

Test applicable OWASP vulnerability categories, prioritizing high-impact weaknesses.

Agent 4 — Business Logic

Investigate workflow bypasses, privilege escalation, payment logic, access control, and workflow inconsistencies.

Agent 5 — API Security

Test API authorization, object-level access control, mass assignment, excessive data exposure, and authentication weaknesses.

Agent 6 — Injection Testing

Investigate SQL injection, command injection, SSTI, XSS, and other applicable injection vulnerabilities using non-destructive verification.

Agent 7 — Sensitive Data Exposure

Identify accidental exposure of credentials, secrets, private information, configuration files, and sensitive endpoints.

Agent 8 — Vulnerability Verification

Independently reproduce suspected vulnerabilities and eliminate false positives.

Agent 9 — Impact and Severity Assessment

Determine the actual security impact, realistic attack prerequisites, affected assets, and potential severity.

Agent 10 — Report Generation

Produce complete, evidence-backed HackerOne reports.

Agents must share findings through a centralized database to avoid duplicated work.

6. High and Critical Vulnerability Prioritization

Prioritize research into:

Account Takeover.
Broken Authentication.
Broken Access Control.
IDOR / BOLA.
Privilege Escalation.
Authentication and Authorization Bypass.
Pre-Account Takeover.
Session and Token Vulnerabilities.
OAuth Security Flaws.
Password Reset Vulnerabilities.
API Authorization Issues.
Critical Business Logic Flaws.
SQL Injection.
Server-Side Request Forgery.
Remote Code Execution.
Sensitive Information Disclosure.
Payment and Financial Workflow Vulnerabilities.

Do not artificially upgrade severity. Severity must be supported by demonstrated impact.

7. Vulnerability Verification

Every suspected finding must be passed to an independent verification agent.

The verification agent must:

Reproduce the suspected issue.
Confirm the affected endpoint and parameters.
Establish the required authentication level.
Determine whether the issue is exploitable.
Identify security impact.
Check whether the issue is already documented.
Eliminate false positives.
Record reproducible evidence.

Use non-destructive proof-of-concept techniques. Do not modify, delete, or disrupt real user data.

8. Escalation Assessment

For every verified finding, run an additional impact-assessment stage.

Investigate whether the vulnerability can lead to:

Unauthorized account access.
Horizontal privilege escalation.
Vertical privilege escalation.
Exposure of sensitive information.
Access to additional in-scope resources.
Authentication bypass.
Unauthorized administrative functionality.
Chained vulnerabilities with demonstrable impact.

Only perform escalation within explicit program authorization and without affecting other users or production data.

9. Evidence Collection

For every confirmed vulnerability, save:

Complete affected URL.
HTTP method.
Relevant request parameters.
Sanitized HTTP request and response.
Reproduction steps.
Required account roles.
Expected behavior.
Actual behavior.
Security impact.
Proof-of-concept evidence.
Severity justification.

Include Burp Suite-compatible HTTP requests and reproducible cURL commands.

Remove credentials, session secrets, and personal information from stored reports.

10. Reporting

Generate a complete report for every verified finding:

Vulnerability title.
Executive summary.
Affected asset.
Vulnerability classification.
Severity and CVSS justification.
Preconditions.
Detailed reproduction steps.
Sanitized HTTP requests.
Sanitized HTTP responses.
cURL reproduction command.
Demonstrated impact.
Root cause.
Recommended remediation.
Supporting evidence.

Do not automatically submit reports without researcher approval.

11. Continuous Automation

Implement:

Persistent scan state.
Per-program scan queues.
Per-host scan queues.
Agent progress monitoring.
Automatic recovery from interrupted scans.
Duplicate finding detection.
Scheduled rechecks where program policies permit.
Scan history and audit logs.
Centralized findings database.
Resource and rate-limit management.

Never restart a scan blindly. Resume from its last completed checkpoint.

12. Final Objective

Build a scalable, multi-agent HackerOne automation platform that continuously discovers eligible programs, retrieves their authorized scopes, maps their attack surfaces, conducts deep security testing, independently verifies findings, evaluates genuine impact, and produces professional HackerOne reports.

Quality and verified impact are more important than the number of requests or vulnerabilities discovered.

Strictly enforce each program’s authorization, scope, testing restrictions, and data-handling requirements.
