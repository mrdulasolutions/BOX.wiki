# Compliance and Trust Center

This page maps what compliance posture the cloud plugin can claim, with authoritative Box-official URLs you can cite to auditors.

> For the comprehensive deployment-model crosswalk (cloud vs hybrid vs on-prem air-gapped), see the [BOX-Onprem repo's compliance-by-deployment.md](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/compliance-by-deployment.md). Same compliance landscape applies; that doc breaks it down by deployment choice.

## Quick crosswalk

| Regulation | Cloud plugin? | Required Box plan | Notes |
|---|---|---|---|
| **HIPAA** | Yes | Enterprise / Enterprise Plus / Enterprise Advanced | Sign BAA with Box. Box AI is in HIPAA scope. |
| **GDPR / UK DP** | Yes | All plans | Pick Box Zones region (EU/UK). |
| **PCI DSS** | Yes | All plans | Box is Level 1 certified. |
| **FedRAMP Moderate** | Yes | Box for Federal (GovCloud) | Separate procurement via Carahsoft/NASPO. |
| **FedRAMP High** | Yes | Box for Federal (GovCloud) | Authorized Jan 2025 by VA sponsor; covers Box AI + Hubs. |
| **DoD IL4 (CUI)** | Yes | Box for Federal (GovCloud) | Documented in [Box for Government](https://www.box.com/government). |
| **DoD IL5** | **Not currently claimed** | — | Verify with Box sales before committing. |
| **ITAR** | Yes | Box for Federal + US-persons-only | GovCloud only. |
| **EAR** | Yes | Box for Federal | GovCloud only. |
| **IRS 1075** | Yes | Box for Federal | GovCloud only. |
| **CJIS** | Yes | Box for Federal | GovCloud only. |
| **StateRAMP / GovRAMP** | Yes | Box for Federal | GovCloud only. |
| **FINRA / SEC 17a-4** | Yes | Enterprise+ + Box Governance | Retention add-on required. |
| **GxP / 21 CFR Part 11** | Yes | Box GxP offering | Separate paid offering. |
| **GLBA** | Yes | Enterprise+ | Standard Box DPA. |

## Authoritative Box sources (cite these to auditors)

| Topic | URL |
|---|---|
| Box Trust Center landing | https://www.box.com/trust |
| Security & compliance overview | https://www.box.com/security-compliance |
| FedRAMP (Moderate + High) | https://www.box.com/fedramp |
| Government / Federal procurement | https://www.box.com/government |
| Box AI FedRAMP High | https://www.box.com/industries/government-federal |
| HIPAA support FAQ | https://support.box.com/hc/en-us/articles/360044194833 |
| GxP offering | https://www.box.com/gxp |
| Box Zones (data residency) | https://www.box.com/zones |
| FedRAMP achievement press release (Jan 2025) | https://www.boxinvestorrelations.com/news-and-media/news/press-release-details/2025/Box-Achieves-FedRAMP-High-Authorization/default.aspx |
| Developer Security guide (Box for Federal endpoints) | https://developer.box.com/guides/security/fedramp |
| Box and US state privacy laws (CCPA) | https://blog.box.com/box-and-privacy-readiness-keeping-us-state-privacy-laws |

NDA-gated documents (request via your Box CSM or sales rep):

- SOC 1 / SOC 2 / SOC 3 attestation reports
- ISO 27001 certificate (scope summary is public; full cert via CSM)
- FedRAMP package (SSP / SAR / POA&M)
- Information Security Policy Overview

## Caveats Box doesn't always emphasize

### 1. Shared-responsibility model

Box's certs cover **Box's controls**. They do NOT automatically cover your configuration. From Box's [HIPAA FAQ](https://support.box.com/hc/en-us/articles/360044194833): *"compliance is a shared responsibility... customers must configure Box correctly to maintain compliance."*

Configuration matters: external sharing settings, retention policies, KeySafe key management, Box Shield DLP rules, folder ACLs, user roles.

### 2. BAA tier gate

You **cannot** sign a HIPAA BAA on Free / Personal / Personal Pro / Starter / Business / Business Plus plans. Storing PHI on those plans puts you out of HIPAA compliance. Upgrade to Enterprise+ before any PHI touches Box.

### 3. GovCloud is a separate environment

Commercial Box tenants do **not** inherit FedRAMP / IL4 / ITAR posture just because Box (the company) holds those certs. You must be on **Box for Federal** — separate plan, separate procurement (Carahsoft / NASPO), separate API endpoints. See [Box for Federal developer guide](https://developer.box.com/guides/security/fedramp).

### 4. Certs Box does NOT publicly claim

- DoD IL5
- ISO 27701, 27036
- C5 (Germany), ENS (Spain), IRAP (Australia)
- FedRAMP+ MDA

If your regulator requires any of these, verify with Box sales — do NOT assume coverage based on related certs.

### 5. Renewal / time-bounded attestations

SOC, ISO, FedRAMP all require ongoing renewal. Box does annual surveillance / continuous monitoring. If your contract requires a specific cert vintage, request the current attestation report from your CSM annually.

### 6. Add-ons frequently required

| Need | Required add-on |
|---|---|
| Retention / legal hold / GxP / FINRA-SEC 17a-4 | Box Governance |
| Customer-managed encryption keys | Box KeySafe |
| Data residency in a specific region | Box Zones |
| DLP, threat detection | Box Shield |

Confirm add-on inclusion with Box sales — not all plan tiers include all add-ons.

### 7. Per-product certification scope

Box does not publish a per-product cert table for Box Drive, Box AI, Box Hubs, etc. The implied position is "platform-wide uniform controls" — if your auditor requires explicit per-product attestation, request via CSM.

## Workspace declaration

`_box-memory.json.settings` supports declaring your compliance target:

```yaml
settings:
  compliance_target: hipaa | fedramp-moderate | fedramp-high | il4 | itar | gxp | gdpr | null
  box_plan: business | enterprise | enterprise-plus | enterprise-advanced | box-federal
  box_addons: [governance, keysafe, zones, shield]
  box_zone: us-east | us-west | gov | eu-ireland | eu-germany | uk | au-sydney | jp-tokyo | sg-singapore
  baa_signed: <date or null>
```

[[box-status]] reads these and flags mismatches (e.g., declared HIPAA but plan = Business → fail).

## See also

- [BOX-Onprem compliance-by-deployment.md](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/compliance-by-deployment.md) — full deployment-model crosswalk
- [[Tier Matrix]] — what each tier unlocks
- [[box-status]] — surfaces compliance config + mismatches
- [[Authentication]] — auth-mode tier requirements
