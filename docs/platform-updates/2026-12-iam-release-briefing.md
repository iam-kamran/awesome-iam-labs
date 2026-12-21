# IAM platform update briefing — December 2026

**Reviewed:** 14 December 2026  
**Scope:** Microsoft Entra ID, Okta Identity Engine / Identity Governance, and SailPoint Identity Security.  
**Status labels:** GA means generally available; Preview / Early Access capabilities should be tested only in eligible non-production tenants.

This briefing captures changes with practical implications for identity engineering. Always confirm tenant eligibility, licensing, regional rollout, and the current vendor documentation before implementing a change.

## Microsoft Entra ID

### Changes worth tracking

- **External MFA is generally available.** Entra remains the policy decision point while an external MFA provider supplies the additional factor. Update any authentication-method architecture notes to distinguish External MFA from legacy custom controls.
- **Agent identity lifecycle governance is expanding.** Entra Agent ID lifecycle policies can check sponsorship, need, and activity; an out-of-the-box policy can disable agent identities inactive for 60 days. Sponsor accountability and orphaned-agent handling deserve explicit operational procedures.
- **Dynamic permissions for permission remediation (Preview)** can identify over-privileged agent identities in connected applications and recommend remediation.
- **MemberOf Next and Transitive Reports To dynamic group membership (Preview)** introduce new membership patterns that affect group design, dynamic-rule testing, and downstream provisioning.
- **Relative time-based Lifecycle Workflow triggers are GA**, enabling workflows to run before or after user lifecycle milestones.
- **Resource policy (Preview)** extends tenant governance toward preventive guardrails that can block risky resource changes; assess its scope and exclusions before using it.

### Upcoming authentication change

Microsoft-provided SMS and voice authentication delivery is scheduled to retire starting **1 February 2027**. Organizations relying on these methods should inventory usage, communicate with users, and plan migration to stronger methods such as passkeys. Customer-managed telecom providers configured through the Microsoft Security Store are not affected by this retirement.

### Suggested Entra lab

**Agent identity lifecycle and least privilege**
1. Create or model an agent identity with a named human sponsor and documented owner.
2. Record its authentication method, app/resource permissions, last activity, and lifecycle purpose.
3. Simulate sponsor departure or reassignment and an inactive agent.
4. Evaluate lifecycle-policy notifications and disablement behaviour in a test tenant.
5. For the Preview dynamic-permissions capability, compare detected excess permissions with the intended least-privilege baseline.
6. Capture audit evidence, exception handling, rollback, and reactivation controls.

**Troubleshooting extension:** investigate why an agent was not disabled (missing sponsor, activity signal, policy scope, licensing, or workflow execution) and distinguish an agent sign-in failure from an authorization or lifecycle-governance failure.

Official references:
- [Microsoft Entra releases and announcements](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new)
- [What's new in Microsoft Entra — December 2026](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/whats-new-in-microsoft-entra-december-2026/4556459)
- [Microsoft Entra Agent ID — What's new](https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id)
- [Microsoft Entra security updates: passkeys and SMS/voice retirement](https://www.microsoft.com/en-us/security/blog/2026/07/13/microsoft-entra-id-security-updates-passkeys-are-the-default-authentication-method-in-entra-id/)

## Okta

### Changes worth tracking

- **Configuration Designer** provides a visual graph for AI-agent callers, resource connections, and agent-to-agent relationships. This creates a useful access-review and unintended-trust inspection scenario.
- **Import AI agents from n8n** and **Cross App Access (XAA) for Agent Gateway** expand governance and delegated access patterns for agents calling MCP servers. XAA exchanges user identity for a short-lived token scoped to the MCP server.
- **Phishing-resistance messaging** in authentication policy rules helps admins identify rules that do not enforce phishing-resistant authentication.
- **Multiple device assurance policies (Early Access)** can be combined using an all-of condition, allowing a rule to enforce multiple device posture requirements.
- **Office 365 incremental imports** and the fix for large AD full-import memory exhaustion are relevant to directory and application provisioning operations.

### Security advisories — 8 December 2026

Okta published two medium-severity advisories (CVSS 5.3–6.8) and stated that its monitoring found no evidence of exploitation:
- **CVE-2026-141559:** HTTP response parsing during device registration in the Okta On-Prem MFA Agent.
- **CVE-2026-141558:** pagination link origin validation in the `okta-sdk-nodejs` SDK.

Administrators should identify deployed On-Prem MFA Agent versions and ask application teams to inventory Okta SDK dependencies, then follow the remediation versions and instructions in each advisory. Do not assume a tenant-only upgrade addresses SDKs embedded in custom applications.

### Suggested Okta labs

**Agent-to-MCP access and policy validation**
1. Map an agent, its caller, target MCP server, and required scopes.
2. Model a least-privilege access design and identify an intentionally over-broad relationship.
3. Validate the XAA token audience, lifetime, scopes, and user context where the environment supports it.
4. Inspect System Log evidence for the agent/MCP session and denied access.
5. Document revocation, consent, and incident-response steps.

**Provisioning reliability drill:** simulate an AD import or Office 365 incremental-import failure; correlate job status, System Log events, connector configuration, and target-side state before retrying.

Official references:
- [Okta Identity Engine Preview release notes — 2026.50.1 (9 December 2026)](https://help.okta.com/oie/en-us/content/topics/releasenotes/preview.htm)
- [Okta Identity Governance release notes — 2026.50.1](https://help.okta.com/oie/en-us/content/topics/releasenotes/iga/versions/release-iga-2026-50-1.htm)
- [Okta security advisories](https://trust.okta.com/security-advisories/)
- [Okta Security Advisory Summary — December 2026](https://support.okta.com/help/s/article/security-advisory-summary-december-2026?language=en_US)

## SailPoint Identity Security

The latest production release located in this review is dated **11 December 2026**. These notes describe SailPoint's current Identity Security platform (Human Fabric / Agentic Fabric); they should not be treated as IdentityIQ version-specific release notes.

### Changes worth tracking

- **SAP AI Agent Hub SaaS connector:** aggregates AI agents, MCP servers, and relationships between them as non-human identities.
- **Microsoft Entra SaaS connector:** aggregates federated identity credentials associated with Blueprint Identities, and models Entra PIM role assignments at application, service-principal, or administrative-unit scope as resource-specific entitlements.
- **Wiz connector:** aggregates relationships between AI agents and the MCP servers they use.
- **Provisioning retry controls:** administrators can configure retry count (0–24) and interval (1–1,440 minutes), including connector-specific error selection.
- **Effective Privilege campaign filters:** certification campaigns can include or exclude entitlements, access profiles, and roles by privilege level.
- **Operational fixes:** Entra delta aggregation now handles users deleted before detail retrieval; Entra provisioning supports federated custom domains; the Okta connector respects configured page size; and SCIM PATCH operations include paths for core attributes under the documented configuration combination.

### Suggested SailPoint labs

**Entra PIM entitlement aggregation and certification**
1. Connect a non-production Entra tenant and aggregate users, service principals, and scoped PIM assignments.
2. Compare tenant-wide versus resource-specific role visibility.
3. Build a certification campaign filtered by Effective Privilege.
4. Test approval, revocation/remediation, and evidence reporting.
5. Investigate a delta aggregation where a user is deleted during the aggregation window.

**Provisioning retry and reconciliation drill**
1. Trigger a controlled target-side provisioning error in a lab source.
2. Configure a bounded retry policy and connector-specific retry selection.
3. Compare transient errors with permanent validation/authorization errors.
4. Verify whether retrying creates duplicate or inconsistent target state.
5. Reconcile source, identity platform, and target records; document escalation and manual recovery.

Official reference:
- [SailPoint production release notes — 11 December 2026](https://developer.sailpoint.com/discuss/t/production-release-notes-december-11-2026/235740)

## Security advisory monitoring

- **Okta:** a current December 2026 advisory summary and public advisory index were located; see the two CVEs above.
- **Microsoft Entra:** the sources reviewed for this briefing surfaced product and authentication security changes, but no new Entra-specific CVE advisory suitable for a lab was verified in this pass. Continue monitoring the Microsoft Security Response Center and Entra What's New.
- **SailPoint:** the public production release notes were reviewed. A current public SailPoint product security-advisory feed was not verified in this pass; do not interpret that as confirmation that no advisories exist. Check SailPoint support/customer communications and the vendor's security channels for tenant- and version-specific notices.

## Repository work priorities

| Priority | Proposed content | Why it matters |
|---|---|---|
| P1 | Entra agent identity lifecycle, sponsor transfer, inactivity and least-privilege lab | New operational surface; teaches ownership, lifecycle and risk controls for non-human identities. |
| P1 | Okta agent-to-MCP / XAA troubleshooting lab | Builds on the repository's existing SAML/OIDC and workload identity material with current agent authorization patterns. |
| P1 | SailPoint Entra PIM entitlement aggregation and certification lab | Connects Entra role governance to IGA aggregation, certification and remediation. |
| P2 | SailPoint provisioning retry and aggregation failure runbook | Adds realistic operations practice around transient failures, deleted users, retries and reconciliation. |
| P2 | Okta December 2026 security-advisory response checklist | Turns CVE awareness into version inventory, dependency discovery, remediation evidence and change control. |
| P2 | Entra SMS/voice retirement readiness checklist | Creates a dated migration plan before 1 February 2027, including user communications and exception handling. |

## Maintenance notes

- Keep release-specific material dated and label GA, Preview, and Early Access distinctly.
- Separate IdentityIQ-specific guidance from SailPoint Identity Security Cloud / Human Fabric release notes; do not imply the SaaS release applies to IdentityIQ.
- For every lab, include prerequisites, required licensing, expected result, negative test, evidence to collect, cleanup, and known limitations.
- Revalidate links and product behaviour before reusing this briefing; vendor release notes and rollout status change frequently.

---
*Reviewed 14 December 2026. This is an educational summary, not a substitute for vendor advisories, support guidance, or change approval.*
