# Enforcement Precedents — Australian Gambling 2023–2025

These are real enforcement actions. Cite them when the violation pattern matches — it makes
the risk concrete for developers and product teams.

---

## Tabcorp — VGCCC — $4.6M Fine (August 2024)

**Operator:** Tabcorp Holdings Limited
**Regulator:** VGCCC (Victorian Gambling and Casino Control Commission)
**Penalty:** $4,600,000 — record fine at time of issue

**Breaches:**
1. Insufficient responsible gambling training for staff (multiple violations, August 2020 – February 2023)
2. Unauthorised direct marketing material sent to a customer who had opted out of marketing
   (self-excluded customer received promotional communications)

**Root cause for software teams:**
- Marketing suppression logic was not linked in real-time to the customer's exclusion/opt-out status
- Customer self-exclusion flag was updated in one system but not propagated to the marketing communications system
- Staff training records were not maintained in a verifiable way within the platform

**Remediation ordered:**
- Tabcorp directed to overhaul internal systems for responsible gambling compliance
- Enhanced player safety measures required
- Staff training tracking system improvements mandated

**When to cite this:** Any time a developer is building notification suppression, marketing opt-out, or self-exclusion status propagation across systems. The root cause was a data sync failure between exclusion records and marketing systems.

---

## PointsBet — ACMA — $500,800 Fine + Compliance Undertaking (2024)

**Operator:** PointsBet Australia
**Regulator:** ACMA (Australian Communications and Media Authority)
**Penalty:** $500,800 (spam law breaches) + court-enforceable undertaking

**Investigation commenced:** February 2024
**Breaches:**
1. Sent push notifications and SMS messages to BetStop-registered (self-excluded) customers
2. Sent 800+ promotional messages without a functional unsubscribe mechanism
3. Failed to close BetStop-registered customer accounts promptly (ACMA noted 7 days was practicable; PointsBet exceeded this)

**Root cause for software teams:**
- BetStop check was not performed before the notification dispatch pipeline
- Push notifications were not classified as "regulated electronic messages" requiring unsubscribe
- BetStop status updates were not triggering immediate account closure workflows
- Inactive accounts were not included in BetStop screening sweeps

**Compliance undertaking required:**
- Audit of entire compliance framework
- Staff training on BetStop obligations
- Implement BetStop compliance policy
- Self-report any future IGA non-compliance
- Implement regular automated BetStop screening of ALL accounts (active and inactive)

**ACMA Chair statement:** *"There are no excuses for gambling companies that fail to understand their legal obligations [under the IGA]."*

**When to cite this:** Any code that sends notifications, emails, or SMS without a BetStop check. Any push notification lacking an unsubscribe mechanism. Any account closure workflow that doesn't process BetStop matches promptly.

---

## SkyCity SA — AUSTRAC — $67M Penalty (June 2024)

**Operator:** SkyCity Entertainment Group (South Australia casino)
**Regulator:** AUSTRAC
**Penalty:** $67,000,000 — Federal Court civil penalty

**Background:** AUSTRAC launched civil penalty proceedings against SkyCity for serious and systemic AML/CTF failures at its Adelaide casino.

**Breaches:**
- Inadequate transaction monitoring systems
- Insufficient customer due diligence — particularly for high-risk customers
- Failure to identify and report suspicious matters in a timely manner
- Inadequate AML/CTF program — treated as a compliance checkbox rather than a genuine risk management framework

**Root cause for software teams:**
- Transaction monitoring was rules-based and static — did not adapt to emerging patterns
- CDD records were incomplete and not updated on an ongoing basis
- Suspicious matter workflows were not automated — relied on manual identification

**When to cite this:** Any code touching transaction processing, customer risk scoring, or suspicious matter reporting. Particularly relevant for SA-operating platforms.

---

## VGCCC — Underage Gambling Fines — $500,000 (2025)

**Regulator:** VGCCC
**Penalty:** $500,000 in fines to multiple venues

**Background:** Record-breaking fines issued to venues that allowed access to gaming areas by individuals under 18.

**Relevance for software teams:**
- Age verification gates must be robust — not just a date-of-birth picker
- Pre-verification is now mandatory before any account creation or deposit (NCPF Measure 10)
- Any feature that could allow a minor to access wagering services is a critical compliance failure

---

## ACMA — Ongoing Site Blocking (Since 2017)

**Regulator:** ACMA
**Actions:** 1,000+ illegal gambling sites blocked as of 2024

**Pattern:** ACMA actively identifies and blocks offshore operators offering prohibited services (online casino, in-play betting) to Australian residents.

**Relevance for software teams:**
- In-play betting via app is not a grey area — it's a hard prohibition
- Online casino features are not a grey area — they're criminal offences
- VPN workarounds do not absolve the operator of liability

---

## Australian Classification Board — Loot Box / Simulated Gambling (September 2024)

**Regulator:** Australian Classification Board
**Action:** Mandatory classification rules for video games with gambling-like mechanics

**New classifications from September 2024:**
- Paid loot boxes (in-game purchases with element of chance): minimum M rating (not recommended under 15)
- Simulated gambling (casino-style games): minimum R18+ rating — legally restricted to adults

**Relevance for software teams:**
- Any app with loot boxes or casino-style mini-games must carry correct age rating and enforce age gate
- Social casino features (play-for-fun pokies, etc.) classified as R18+ — must not be accessible to under-18s
- This applies even when no real money is wagered — the "simulated gambling" classification is based on mechanic, not currency

---

## Quick Reference — Penalty Lookup

| Case | Penalty | Violation Type |
|---|---|---|
| Tabcorp (VGCCC, 2024) | $4,600,000 | Responsible gambling + marketing to self-excluded customer |
| SkyCity SA (AUSTRAC, 2024) | $67,000,000 | AML/CTF program failures |
| PointsBet (ACMA, 2024) | $500,800 | BetStop non-compliance + Spam Act |
| VGCCC venues (2025) | $500,000 | Underage gaming access |
| IGA corporate breach (max) | $1,800,000/day | Illegal online casino / in-play betting |
| Credit card ban breach | $247,500/transaction | Accepting credit card for wagering |
| Privacy Act breach | From $63,000 | Non-compliant privacy policy (automated decisions) |
