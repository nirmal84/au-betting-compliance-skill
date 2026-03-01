# Regulations by State — Reference

## Table of Contents
1. [Federal](#federal)
2. [Victoria (VIC)](#victoria)
3. [New South Wales (NSW)](#nsw)
4. [Queensland (QLD)](#qld)
5. [South Australia (SA)](#south-australia)
6. [Western Australia (WA)](#western-australia)
7. [Tasmania (TAS)](#tasmania)
8. [Northern Territory (NT)](#northern-territory)
9. [Australian Capital Territory (ACT)](#australian-capital-territory)

---

## Federal

### Interactive Gambling Act 2001 (IGA) — as amended
**Administered by:** ACMA (Australian Communications and Media Authority)

**Core prohibitions (what software must NOT do):**
- Offer or advertise online casino games (pokies, blackjack, roulette, poker) to Australian residents — s15
- Offer in-play sports betting via internet or app — s8A (phone-based racing in-play is permitted)
- Allow a BetStop-registered individual to open an account — s61MB
- Provide wagering services to a BetStop-registered individual — s61MB
- Send marketing communications to a BetStop-registered individual — s61MB
- Accept credit card or digital currency deposits for online wagering — Credit Card Ban (June 2024)

**BetStop technical obligations (IGA s61MB + Register Rules):**
- All licensed interactive wagering providers MUST connect to BetStop API
- Check must be performed before: account opening, resuming dormant account, sending any promotional communication
- On positive match: close account "as soon as practicable" (ACMA guidance: aim for 24–72 hours max); refund all funds
- Must promote BetStop in-app and on website (Register Rules s24) with link to betstop.gov.au
- Must not disclose to the customer that the match was found via BetStop

**NCPF — National Consumer Protection Framework (10 Measures):**
- Measure 1: Voluntary pre-commitment (spending/time limits, set before or during play)
  - Implementation: Registration flow must include deposit limit prompt screen (cannot be skipped without explicit opt-out). Decrease = immediate effect. Increase = 7-day cooling-off period. Enforce server-side.
- Measure 2: Activity statements — account summaries available on demand
  - Implementation: Automated monthly statement generation and email dispatch. Must include total deposits, withdrawals, net win/loss. In-app statement history viewer. Data tracking back to 1 July 2022.
- Measure 3: Deposit limits — must be offered prominently at account creation
- Measure 4: Reality checks — session duration and amount wagered reminders
- Measure 5: Gambling Help Online — 1800 858 858 prominently displayed
- Measure 6: Wagering account closure — 1-click option; no re-activation inducements
  - Implementation: Simple 1-click account closure flow. Suppress all marketing communications upon closure. No re-activation inducements.
- Measure 7: BetStop promotion in-app
- Measure 8: No use of credit for wagering (now enshrined in IGA ban)
- Measure 9: No targeted marketing using betting data without explicit separate consent
- Measure 10: Identity verification before account creation (effective 29 September 2024)
  - Implementation: 72-hour verification deadline — suspend account if not verified within 72 hours. Block withdrawals until verified.

---

### AML/CTF Act 2006 (amended by AML/CTF Amendment Act 2024)
**Administered by:** AUSTRAC

**Key obligations for wagering operators:**
- Register with AUSTRAC as a reporting entity
- Develop and maintain an AML/CTF program (risk-based, not checklist-based, from 2026 reforms)
- Customer Due Diligence (CDD): identify and verify customer identity before providing service
- Enhanced CDD for high-risk customers (politically exposed persons, high-value transactions, suspicious patterns)
- Ongoing monitoring: update customer risk profiles continuously; flag red flags promptly
- Suspicious Matter Reports (SMR): report to AUSTRAC "as soon as practicable" after forming suspicion
- Transaction Threshold Reports (TTR): cash transactions ≥$10,000 within 10 business days
- Record retention: 7 years minimum for all CDD records and transaction reports
- Travel Rule (from March 2026): originator + beneficiary info must accompany all value transfers including crypto
- CDD threshold change (effective 31 March 2026): CDD threshold for gambling services lowered from $10,000 to $5,000
- New SMR/TTR reporting forms (effective 1 July 2026): Expanded reportable details; transitional period allows either format until 30 March 2029
- Structuring detection: Must detect transaction splitting to avoid thresholds
- AML/CTF compliance officer: Must be designated and AUSTRAC notified by 30 May 2026

**2024 Reform timeline:**
- AML/CTF Amendment Act 2024: Royal Assent December 2024
- Tipping-off offence changes: 31 March 2025
- Tranche 2 expansion (lawyers, accountants, real estate): obligations from 1 July 2026
- New CDD and AML/CTF program requirements: 31 March 2026

---

### Privacy Act 1988 (amended by Privacy and Other Legislation Amendment Act 2024)
**Administered by:** OAIC (Office of the Australian Information Commissioner)

**Key amendments effective June 10, 2025:**
- Automated Decision-Making Disclosure: organisations must disclose in their privacy policy:
  - What kinds of personal information are used in automated programs
  - What kinds of decisions are made solely by automated programs
  - What decisions are made with human assistance from automated programs
  - Penalty for non-compliant privacy policy: civil penalties from $63,000
- Enhanced data breach response powers for the Information Commissioner
- Children's Online Privacy Code: due to be registered by December 2026
- Doxxing offences: criminalises targeted release of personal information via carriage services

**Specific to gambling apps:**
- Betting data used for personalisation (odds, marketing, product recommendations) = automated decision-making → must be disclosed
- Any AI/ML-based responsible gambling risk scoring triggers the automated decision disclosure obligation
- NCPF Measure 9: separate explicit consent required to use betting data for targeted marketing

---

### Spam Act 2003
**Administered by:** ACMA

**Requirements for electronic marketing from wagering apps:**
- Every commercial electronic message (email, SMS, push notification) must:
  - Be sent with recipient's consent (express or inferred)
  - Identify the sender clearly
  - Include a functional unsubscribe mechanism
- Push notifications from gambling apps are treated as "regulated electronic messages" — unsubscribe required
- Penalty: PointsBet fined $500,800 in 2024 for sending 800+ messages without unsubscribe functions

---

### Geolocation Requirements
**Required by:** Federal and state/territory laws

**Key obligations for wagering platforms:**
- Must confirm user is within Australia before allowing wagering
- Must apply state-specific rules based on user location (especially for inducements/promotions)
- Must block users from prohibited jurisdictions
- NSW: suppress ALL promotional/inducement content for NSW-located users — strictest inducement definition in Australia
- SA: validate bet types against approved contingencies for SA-located users

**Technical implementation:**
- IP-based geolocation plus device-level GPS verification
- Server-side geo-check on every session and ideally on each bet placement
- State-level geo-fencing to apply state-specific promotional and product rules
- VPN/proxy detection to prevent circumvention
- Log geolocation data with timestamps for regulatory audits

---

## Victoria

**Regulator:** Victorian Gambling and Casino Control Commission (VGCCC)
**Primary legislation:** Gambling Regulation Act 2003

### Key Software Obligations

**YourPlay pre-commitment system:**
- Mandatory connectivity for all venue operators' gaming machines
- Technical requirements: VGCCC Victorian Player Account Equipment Technical Requirements document
- Software must interface with Intralot monitoring system via SMIB (Set-Top Module Interface Board)
- Players must be able to set deposit/time limits before play commences
- Connectivity must be maintained — VGCCC issues directions for non-compliant venues (see IGS direction 2024)

**National Gaming Machine Standard v12.1 (effective 1 August 2026):**
- Prohibits celebratory sounds or visuals when player loses money (even if partial return shown)
- Prohibits display of previous game results to challenge "win is due" misconceptions
- Defines "near misses" and prohibits programmable near-miss game design
- Cash load-up limit for EGMs reduced to $100 (down from $1,000) — effective 1 December 2025

**Responsible gambling obligations:**
- Venue operators must display prominent responsible gambling signage and resources
- Direct marketing to customers who have opted out or self-excluded: prohibited
- Tabcorp fined $4.6M (August 2024) for: (a) insufficient responsible gambling training, (b) unauthorised direct marketing to self-excluded customer

**Wagering and betting licence (Tabcorp VIC):**
- Pari-mutuel and fixed odds betting permitted
- Point of consumption tax: 15% on net wagering revenue exceeding $1M threshold (from 1 July 2024)

---

## NSW

**Regulator:** Liquor & Gaming NSW (L&GNSW) / Independent Liquor & Gaming Authority (ILGA) / NSW Independent Casino Commission (NICC)
**Primary legislation:** Gaming Machine Act 2001, Unlawful Gambling Act 1998

### Key Software Obligations

**Responsible gambling codes of practice:**
- NSW requires implementation of responsible gambling codes including spending limits, self-exclusion, and harm minimisation messaging
- No VIP or promotional signage promoting gaming areas (2023 ban on "VIP room", "golden room", etc. — relevant to any digital equivalent)

**Cashless gaming:**
- NSW cashless gaming trial concluded September 2024, incorporating features such as spending limits
- Operators must comply with any ongoing conditions from the trial outcome
- Account-based wagering requires robust identity linkage

**Inducement restrictions (⚠️ Strictest in Australia):**
- Expanded definition of "inducement" captures any offer of enhanced conditions, additional benefits, or enhanced gambling products — including account-opening incentives
- Even a disclaimer "not available in NSW" does not absolve a breach if the ad is visible to NSW users
- Geolocation-based suppression of ALL promotional content is required for NSW users
- Penalties: up to $11,000 (individual) / $110,000 (corporation) per breach

**Gaming machine specifics:**
- 50% of Australia's poker machines are in NSW — strict socioeconomic impact assessments for new machine approvals
- EGM software must comply with national standards as interpreted by L&GNSW

---

## Queensland

**Regulator:** Queensland Office of Liquor and Gaming Regulation (QOLGR) / Office of Regulatory Policy (QORP)
**Primary legislation:** Wagering Act 1998, Gaming Machine Act 1991

### Key Software Obligations

**Advertising restrictions (unique to QLD):**
- Gambling advertising is prohibited during live sporting event broadcasts
- This applies to: TV, radio, and digital channels accessible during live sport
- Mobile app push notifications promoting gambling during live sport = potential breach
- Implementation: app must have a timing-aware gate for marketing notifications referencing live sports events

**Responsible gambling:**
- QLD places strong emphasis on self-exclusion programs and counselling referrals
- Operators must provide access to self-exclusion options and counselling services in-app
- Five casino licence holders in QLD — The Star's QLD licences were suspended (suitability concerns, 2024)

**Technical certification:**
- Queensland Racing Act: totalisator and wagering software must meet QOLGR technical certification requirements before deployment
- Software changes to racing/betting systems may require re-certification

---

## South Australia

**Regulator:** Independent Gambling Authority (IGA) / Consumer and Business Services (CBS)
**Primary legislation:** Casino Act 1997, Lottery and Gaming Act 1936

### Key Software Obligations (⚠️ Commonly Missed)

**SA Barring Program — separate from BetStop:**
- SA operates its own barring program that predates BetStop and runs completely independently
- BetStop does NOT replace SA's barring program — operators must integrate BOTH
- Barred individuals in SA must be prevented from: opening accounts, placing bets, receiving marketing
- Contact: gamblingadministration@sa.gov.au for operator integration queries

**AUSTRAC enforcement history:**
- SkyCity SA was ordered to pay $67M penalty (June 2024) for AML/CTF failures
- This sets expectations for the level of AML control sophistication expected in SA-operating platforms

**Responsible gambling codes:**
- CBS requires operators to comply with SA-specific responsible gambling codes
- Must display SA-specific gambling help resources in addition to national helpline

---

## Western Australia

**Regulator:** Department of Local Government, Sport and Cultural Industries (Racing, Gaming and Liquor)
**Primary legislation:** Racing and Wagering WA Act 2003, Casino Control Act 1984

### Key Software Obligations (⚠️ Unique Regime)

**EGM prohibition — critical platform restriction:**
- Electronic gaming machines (pokies) are ONLY permitted at Crown Casino Perth
- EGMs in clubs and hotels: completely prohibited (unlike every other state)
- Any wagering app feature resembling EGM functionality must be gated to exclude WA users OR restrict access to Crown Casino context

**Online gambling:**
- Online sports betting and racing wagering is permitted
- Online poker and casino games remain prohibited under IGA (federal) — same as all states

**Crown Casino Perth:**
- Perth casino licence suitability concern resolved July 2025
- Crown Perth subject to ongoing regulatory monitoring

**Lottery:**
- Lotteries in WA are state-owned and operated — no third-party lottery operators
- Any lottery or lottery-adjacent feature must verify WA exclusion

---

## Tasmania

**Regulator:** Tasmanian Liquor and Gaming Commission (within Treasury and Finance)
**Primary legislation:** Gaming Control Act 1993

### Key Software Obligations

**Tasmanian Gaming Licence (TGL):**
- TGL required with specific endorsements for each service type: race wagering, sports betting, simulated gaming, betting exchange
- Licence valid for up to 5 years, renewable
- Endorsement coverage must match services offered — offering services outside endorsement scope is a breach

**Responsible gambling:**
- Mandatory Responsible Gambling Code of Practice
- Self-exclusion access, harm minimisation messaging, and counselling referral requirements

**Technical requirements:**
- Gaming systems must comply with Tasmanian rules and standards
- Changes to betting systems may require Commission notification or approval

---

## Northern Territory

**Regulator:** Northern Territory Racing and Wagering Commission (NTRWC)
**Primary legislation:** Racing and Wagering Act 2024 (replacing earlier Racing and Betting Act)

### Key Software Obligations (⚠️ Most Popular Licensing Jurisdiction)

**Licensing:**
- NT is the most popular licensing jurisdiction for online wagering operators in Australia
- Sports Bookmaker Licence or Betting Exchange Licence required
- Licensee's nominee and customer support staff taking telephone bets must be physically located in the NT

**Technical evaluation:**
- Wagering systems must be evaluated and approved by the Director before deployment
- Proprietary software platforms require extensive approval process
- All betting and financial records must be maintained electronically and supplied to NTRWC on request

**Mandatory Code of Practice (revised August 2022):**
- Responsible Gambling Code of Practice compliance is mandatory
- Includes deposit limits, self-exclusion, activity statements, and harm minimisation messaging
- Must display NT-specific responsible gambling resources

**Record keeping:**
- Full audit logging of all bets and financial transactions — electronic records required
- Records must be available for NTRWC inspection at any time

---

## Australian Capital Territory

**Regulator:** ACT Gambling and Racing Commission
**Primary legislation:** Race and Sports Bookmaking Act 2001 (ACT), Interactive Gambling Act 1998 (ACT), Gaming Machine Act 2004 (ACT)

### Key Software Obligations

**Harm minimisation:**
- Mandatory harm minimisation code with penalties for breaches — applies across all gambling providers
- Must comply with NCPF as implemented in ACT
- Self-exclusion, responsible gambling messaging, and helpline display requirements

**Licensing:**
- Bookmaker licences and permits required for operating in ACT
- Must meet minimum standards set by the Commission's mandatory code

---

## Cross-Jurisdictional Notes

**When building for national deployment:**
1. Always implement for the most restrictive state first — usually VIC or SA
2. SA is the most commonly missed jurisdiction due to the separate barring program
3. WA is the most restrictive for EGM-style features — gate these users explicitly
4. QLD's live sport advertising restriction requires real-time awareness of broadcast schedules
5. Federal obligations (BetStop, IGA, credit card ban) apply to ALL states regardless of licence location
6. NT is the most popular licensing jurisdiction — if your operator is NT-licensed, ensure wagering system passes NTRWC technical evaluation and staff location requirements are met
7. TAS requires specific licence endorsements per service type — verify endorsement coverage before launch
8. ACT has mandatory harm minimisation codes with penalties — implement ACT-specific code requirements
