# IAM platform update delta — 21 December 2026

**Reviewed:** 21 December 2026  
**Purpose:** Incremental updates since the 14 December briefing. Confirm tenant eligibility, licensing, rollout status, and exact remediation instructions in vendor documentation before implementation.

## Microsoft Entra ID

The official [Entra releases and announcements](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new) page now highlights additional identity governance and agent-management capabilities:

- **Automated lifecycle management of agent identities (GA):** lifecycle policies assess human sponsorship, business need, and recent activity; the documented out-of-box policy disables agent identities inactive for 60 days.
- **Microsoft MCP Server for IT Admins (GA):** AI agents can read and manage Entra data and read Intune data through natural-language interactions. Treat this as a privileged administrative integration: scope permissions, validate auditability, and test approval/confirmation boundaries.
- **Dynamic permissions for permission remediation (Preview):** detect excessive permissions held by agent identities and review recommended remediation.
- **Relative time-based Lifecycle Workflow triggers (GA):** schedule workflows around lifecycle milestones using offsets.
- **MemberOf Next and Transitive Reports To (Preview):** test nested/group-derived dynamic membership and downstream access changes.

The **1 February 2027** retirement date for Microsoft-provided SMS and voice authentication remains an operational deadline. Build an inventory, identify impacted populations, plan passkey or other stronger-method enrollment, and test recovery and exception paths. Customer-managed telecom providers configured through the Microsoft Security Store are not affected.

### Lab additions
1. Inventory agent identities, sponsors, permissions, and last activity.
2. Test sponsor reassignment and inactivity-driven disablement in a non-production tenant.
3. Evaluate the MCP Server for IT Admins permission model and audit events; use read-only tasks first, then separately test approved administrative actions.
4. Test dynamic group membership changes and confirm downstream application provisioning.
5. Create an SMS/voice retirement readiness checklist with user communications, enrollment, recovery, and exception evidence.

Official sources:
- [Microsoft Entra releases and announcements](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new)
- [Microsoft Entra December 2026 update](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/whats-new-in-microsoft-entra-december-2026/4556459)
- [Microsoft Partner Center — December announcements and SMS/voice retirement](https://learn.microsoft.com/en-us/partner-center/announcements/2026-december)

## Okta

New official release and security information since the previous review:

- **Identity Engine Production 2026.50.1 (15 December):** AI-agent imports from n8n, staged certification campaigns, and integration with external Device Posture Providers using SAML/OIDC assertions.
- **Identity Engine Preview 2026.51.0 (17 December):** JWT Bearer grant type in custom authorization server policy rules for Agent SSO, and AI-agent imports from IBM watsonx Orchestrate.
- **CVE-2026-135413 (15 December):** indirect prompt injection through untrusted Okta System Log fields in the open-source Okta MCP Server. Versions before **1.1.9** are affected; upgrade to **1.1.9 or later**. Treat System Log values as untrusted data and keep tool permissions narrow.
- Previously reported December advisories remain relevant: **CVE-2026-141559** affects Okta On-Prem MFA Agent versions before 1.8.10; **CVE-2026-141558** affects okta-sdk-nodejs versions 0.1.0–8.2.0, fixed in 8.2.1 or later.

### Lab additions
1. Stage an access certification campaign and compare previewed scope/reviewer assignments with the final campaign.
2. Integrate an external device posture assertion and test malformed, missing, and non-compliant claims.
3. Review JWT Bearer grant configuration and verify audience, issuer, subject, scopes, and token lifetime.
4. Safely reproduce the MCP prompt-injection trust-boundary concept using synthetic log strings; prove that log content is treated as data, not instructions. Do not execute untrusted tool instructions.
5. Create an advisory-response checklist that inventories the MCP server, On-Prem MFA Agent, and SDK dependencies and records patched versions.

Official sources:
- [Okta Identity Engine Production release notes — 2026.50.1](https://help.okta.com/oie/en-us/content/topics/releasenotes/versions/release-prod-2026-50-1.htm)
- [Okta Identity Engine Preview release notes — 2026.51.0](https://help.okta.com/oie/en-us/content/topics/releasenotes/preview.htm)
- [Okta Security Advisory — CVE-2026-135413](https://trust.okta.com/security-advisories/indirect-prompt-injection-via-system-log-fields-in-okta-open-source-mcp-server-cve-2026-135413)
- [Okta Security Advisory — CVE-2026-141559](https://trust.okta.com/security-advisories/http-response-parsing-during-device-registration-in-okta-on-prem-mfa-agent-cve-2026-141559)
- [Okta Security Advisory — CVE-2026-141558](https://trust.okta.com/security-advisories/pagination-link-origin-validation-in-okta-sdk-nodejs-sdk-cve-2026-141558)

## SailPoint Identity Security

The **18 December 2026** production release adds several operationally relevant capabilities:

- **Jenkins On-Prem connector:** supports on-premises Jenkins through a virtual appliance, including CloudBees Jenkins Operations Center and managed controllers.
- **Web Services SaaS connector:** its Connectivity Agent can use uploaded YAML or JSON API documentation to onboard home-grown and non-public applications.
- **SecOps Identity Intelligence MCP server:** adds governed response-action tools, including disabling an account or identity through workflows with approvals, notifications, and audit logging.
- **CrowdStrike Falcon Foundry integration:** adds identity context in Next-Gen SIEM Cases and Workbench; RBAC and tenant-wide response-action controls are also noted in the release.

These are **SailPoint Identity Security / Human Fabric / Agentic Fabric** updates, not IdentityIQ 8.x release notes. Keep the product distinction explicit in all guides. The 15 December SailPoint hardening announcement also says creation and updates of Workflow HTTP actions were temporarily paused while additional security layers were developed; existing active workflows with HTTP actions continue to run. This is an operational change worth checking before designing new HTTP-action labs.

### Lab additions
1. Model Jenkins access through an on-prem virtual appliance and validate aggregation/provisioning boundaries.
2. Onboard a synthetic internal REST application from its OpenAPI YAML/JSON document; test authentication, pagination, schema mapping, and error handling.
3. Exercise governed MCP response actions in a controlled tenant: approval required, denied action, audit trail, and post-action reconciliation.
4. Add an operations note explaining the temporary Workflow HTTP action create/update restriction and support escalation path.

Official sources:
- [SailPoint production release notes — 18 December 2026](https://developer.sailpoint.com/discuss/t/production-release-notes-december-18-2026/236585)
- [SailPoint security hardening and API rate-limit announcement — 15 December 2026](https://developer.sailpoint.com/discuss/t/subject-proactive-hardening-measures-enhanced-api-rate-limits-security-updates-on-sailpoint-identity-security/236238)

## Priority for repository work

| Priority | Proposed change | Reason |
|---|---|---|
| P1 | Okta MCP server advisory response and prompt-injection safety lab | New 15 December advisory; directly relevant to AI-assisted IAM operations. |
| P1 | Entra agent lifecycle and MCP admin governance lab | GA lifecycle controls and new administrative MCP surface. |
| P1 | SailPoint governed MCP response-action lab | Adds approvals and auditability to identity containment operations. |
| P2 | SailPoint Jenkins On-Prem and Web Services SaaS connector labs | Practical connector onboarding and hybrid operations. |
| P2 | Okta staged certification and external device posture lab | Strong operational governance and policy-testing exercises. |
| P2 | SMS/voice retirement readiness checklist | Time-bound migration work before 1 February 2027. |

## Security monitoring limitations

Microsoft Entra's official release page was reviewed; no new Entra-specific CVE advisory suitable for this update was verified in the sources checked. Okta's advisory index was checked and the 15 December MCP Server advisory was confirmed. SailPoint's public release notes and 15 December hardening announcement were checked, but a comprehensive public product-CVE feed was not verified. Do not interpret that as proof that no other vendor advisories exist; continue checking vendor trust/security channels and customer support notices.
