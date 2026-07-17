# Aggregated Table of Contents — Government Declassification Collections

https://www.whitehouse.gov/election-integrity/

High-level map of all overview documents and underlying PDFs across the four top-level folders in this repository. Source indexes:

| Folder | Overview document | Collection title (numbered series) |
|--------|-------------------|------------------------------------|
| `vote-count/` | [OVERVIEW.md](vote-count/OVERVIEW.md) | **1.** Vulnerabilities in Electronic Voting and Ballot-Counting Systems |
| `china/` | [CONTENTS_OVERVIEW.md](china/CONTENTS_OVERVIEW.md) | **2.** China’s Acquisition and Exploitation of American Voter Data |
| `michigan/` | [FILE_INDEX.md](michigan/FILE_INDEX.md) | **3.** Michigan Voter-Registration Investigation |
| `alien/` | [FOLDER_SUMMARY.md](alien/FOLDER_SUMMARY.md) | **4.** Noncitizens on State Voter Rolls |

Most materials are declassified or approved-for-public-release U.S. government records (often redacted), released around July 2026 under White House Government Transparency processes. Many names and details remain withheld.

---

## Table of Contents

1. [What each collection is about](#1-what-each-collection-is-about)
2. [Cross-collection themes](#2-cross-collection-themes)
3. [Aggregated document inventory](#3-aggregated-document-inventory)
   - [3.1 vote-count — Electronic voting & ballot-counting](#31-vote-count--electronic-voting--ballot-counting)
   - [3.2 china — PRC acquisition of U.S. voter data](#32-china--prc-acquisition-of-us-voter-data)
   - [3.3 michigan — Muskegon / Michigan registration investigation](#33-michigan--muskegon--michigan-registration-investigation)
   - [3.4 alien — Noncitizens on state voter rolls](#34-alien--noncitizens-on-state-voter-rolls)
4. [Overview markdown files (meta-indexes)](#4-overview-markdown-files-meta-indexes)
5. [Document counts (approximate)](#5-document-counts-approximate)

---

## 1. What each collection is about

### 1.1 `vote-count/` — Vulnerabilities in Electronic Voting and Ballot-Counting Systems

**About:** Declassified IC and CISA materials on **election infrastructure security**, foreign **influence vs. interference** around the 2020 U.S. elections, and related analytic disputes. Covers how adversaries *could* cyber-target registration databases, pollbooks, and tabulation systems; foreign threat pictures (Russia, China, Iran); alternative/minority analysis on China’s 2020 role; and a retrospective CIA note on Venezuelan interest in electronic voting systems (including historical Smartmatic concern).

**Primary path:** `vote-count/1. Vulnerabilities in Electronic Voting and Ballot-Counting Systems/`

**Audience value:** Infrastructure risk, foreign election threats, and IC process/tradecraft disputes—not a single criminal case file.

---

### 1.2 `china/` — China’s Acquisition and Exploitation of American Voter Data

**About:** Declassified records on **PRC collection and exploitation of U.S. voter and election-related data**, influence planning around U.S. elections, and **internal IC debate** over whether activity should be labeled election influence. Includes a White House statement that voter rolls from at least 18 states (and 200M+ records without state attribution) were compromised; multi-state voter-data products; 2020 assessments (NICA, CIA WIRe, PDB, CIA Note); coordination emails (“massaged” PDB, alternative analysis); and FBI Albany materials (including an **unevaluated** IIR about fraudulent licenses).

**Primary path:** `china/2. China’s Acquisition and Exploitation of American Voter Data/`

**Audience value:** PRC cyber/OSINT collection of voter PII, influence themes, and IC analytic process—not a closed criminal prosecution package.

---

### 1.3 `michigan/` — Michigan Voter-Registration Investigation

**About:** Redacted FBI Detroit case **56D-DE-3407960** on alleged **fraudulent voter-registration applications** linked to a paid canvassing operation in/around **Muskegon, Michigan**, fall 2020. Arc: local referral (Oct 2020) → full-field case (2021) → PIN scoping, declinations, re-authorization → bulk form review (e.g., 91 of 107 apps with no person hit) → canvasser FD-302s (Dec 2023) → lab work and charging discussions → administrative close (Sep 2025) with **no identified prosecutable federal violation** as stated in the close letter.

**Primary path:** `michigan/3. Michigan Voter-Registration Investigation/`

**Audience value:** One federal investigative file (ECs, PIN emails, interviews, timeline, close letter)—eligibility/fraud at the registration stage in a specific locality, not foreign intelligence collection.

---

### 1.4 `alien/` — Noncitizens on State Voter Rolls

**About:** DHS-related materials on **noncitizen voter registration** and **threats to statewide voter registration databases (VRDBs)**. Two complementary lenses: (1) eligibility—SAVE usage vs. non-use, reported counts of noncitizens/deceased on rolls, investigations/notifications; (2) cybersecurity—breach history (Russia, China, Iran, domestic/vendor incidents), exploitation paths (absentee fraud, alter/delete registrants), and operational defenses for election officials.

**Primary path:** `alien/4. Noncitizens on State Voter Rolls/`

**Audience value:** Who is on the rolls (citizenship verification) and how roll systems/data can be attacked or abused.

---

## 2. Cross-collection themes

| Theme | Primary folders | Notes |
|-------|-----------------|-------|
| Election infrastructure / cyber risk | `vote-count`, `alien` | CISA report, NIC vulnerability memo; VRDB threat report |
| Foreign threats to 2020 elections | `vote-count`, `china` | Shared/overlapping NICA and CIA WIRe products appear in both sets |
| PRC voter-data collection | `china`, `alien` (context), `vote-count` (China influence) | Core narrative in `china/`; VRDB history cites PRC breaches |
| IC analytic disputes (China / minority view) | `vote-count`, `china` | Alternative NICM, “massaged PDB,” NIO-Cyber emails |
| Domestic registration fraud / eligibility | `michigan`, `alien` | Muskegon case vs. noncitizen/SAVE policy materials |
| Packaging | All four | Each has a zip archive + `__MACOSX/` metadata (ignore for analysis) |

---

## 3. Aggregated document inventory

### 3.1 vote-count — Electronic voting & ballot-counting

| # | Document | Type | About (one line) |
|---|----------|------|------------------|
| 1 | `CISA Election Report - FINAL.pdf` | CISA report (~6 pp., as of 13 Jul 2026) | Software exams, pen-tests, incident response 2019–2024+; paper ballots, audits, vendor transparency, patch/cert friction |
| 2 | `NICM_VulnerabilitiesInUS2020ElectionInfrastructure_15JAN2020_...pdf` | NICM (15 Jan 2020) | Pre-2020 how adversaries *could* target infrastructure; registration/pollbooks most vulnerable; confidence risk even without vote change |
| 3 | `NICA_ Foreign Threats to 2020 US election_19AUG2020_...pdf` | NICA (19 Aug 2020) | Russia/China/Iran influence vs. interference; Russia denigrating Biden; China preferred Trump defeat; large-scale undetected vote manip judged hard |
| 4 | `NICM_ChinaStepsToInfluenceElection_16OCT2020_...pdf` | NICM alternative analysis (16 Oct 2020) | Minority view: Beijing took some low-level steps against incumbent reelection vs. mainline “no intent to change outcome” |
| 5 | `CIA Wire Memo Summer 2020 DECLASS REDACTED.pdf` | CIA WIRe (1 Jul 2020) | China cyber vs. officials/campaign/voter DBs as possible prelude to ops; not then intending to covertly sway outcome |
| 6 | `CIA Note - Venezuela Machines Intel Memo_29JUNE2026_...pdf` | CIA Note (29 Jun 2026) | Historical IC reporting 2004–2020 on Venezuelan e-voting interest; Smartmatic divestment context |
| 7 | `EMAIL_ICA.CommentsReMinorityView_30DEC2020_...pdf` | FBI/ETA email (30 Dec 2020) | Analytic dispute on how China minority view appears in ICA Key Judgments |
| 8 | `EMAIL_Everyone's favorite topic_23DEC2021_...pdf` | NIO-Cyber email (23 Dec 2021) | Critique of later IC product treating similar China activity differently as “election influence” |

**Also:** `Vulnerabilities-in-Electronic-Voting-and-Ballot-Counting-Systems.zip`, `__MACOSX/`

---

### 3.2 china — PRC acquisition of U.S. voter data

#### White House / public release

| Document | About (one line) |
|----------|------------------|
| `WHTF Government Transparency - States Statement FINAL.pdf` | 13 Jul 2026 statement: ≥18 states’ rolls compromised by PRC; 200M+ records also compromised; lists named jurisdictions |

#### Agency summary products (influence themes)

| Document | About (one line) |
|----------|------------------|
| `Summary - clean - declass marked PART 1.pdf` | PRC 2020 themes: economic recession, COVID response criticism |
| `Summary - clean - declass marked PART 2.pdf` | Themes: racial tension, civil-military/Congress friction, women’s rights, SCS, “war aspirations,” propaganda |
| `Summary - clean - declass marked PART 3.pdf` | Themes: gun proliferation, immigration / migrant-related friction |

#### Voter data collection & exploitation

| Document | About (one line) |
|----------|------------------|
| `18 States Memo - clean - declass mark_Redacted.pdf` | PRC analysis of voter registration from 18 states; person matching / public-opinion use |
| `200M Voter Records Compromised - declass marked_Redacted.pdf` | Longer product on PRC-held leaked datasets; ~204.8M U.S. voter records cited |
| `PRC Collection of US VoterMilitaryData - clean - declass marked_Redacted.pdf` | Mid-2020: consumer, military, and voter DBs for identity verification |
| `PRC Analsyis on US Voter Registration Information - clean - declass marked_Redacted.pdf` | 2019-era multi-state voter analysis for matching/opinion ahead of election |
| `PRC US Voter Data 7 States 2023 - clean - declass marked_Redacted.pdf` | 2023: 2020 voter data for cities in AR, CO, CT, FL, OH, MI, NC |
| `US Voter Registration  for 6 States - clean - declass marked_Redacted.pdf` | Jan 2022 CNE download of public historical rolls for CO, CT, FL, MI, OK, RI |
| `PRC Target 2024 Election 2023 - clean - declass marked_Redacted.pdf` | 2023 discussion of targeting 2024 elections / swing-state interest |
| `PRC U.S. Presidential Election-Related Intelligence in 2020 - clean - declass marked_Redacted.pdf` | PRC OSINT of U.S. government election-security products (mail-in, COVID, timelines) |

#### 2020 assessments & products

| Document | About (one line) |
|----------|------------------|
| `NICA Foreign Threats To 2020 US Election_19AUG2020 DECLASS_REDACTED.pdf` | Same NICA foreign-threat picture (also in vote-count set) |
| `CIA Wire Memo Summer 2020 DECLASS_REDACTED.pdf` | Same CIA WIRe on China cyber prelude (also in vote-count set) |
| `PDB 25JUN2020_DECLASS_REDACTED.pdf` | PDB: Beijing escalating policy-shaping; “black materials” / blackmail vs. officials |
| `Note - Sensitive PRC Reporting from 2018-2020 DECLASS_REDACTED.pdf` | CIA Note: CCP goals re: president’s votes, leverage, swing-state pressure, media |

#### Internal IC emails

| Document | About (one line) |
|----------|------------------|
| `EMAIL_NSA.MassagedPDB_20NOV2020_DECLASS_REDACT.pdf` | Concern NSA “massaged” PDB to avoid direct election links; ICA China section debate |
| `EMAIL_NSA.MassagedPDB_23NOV2020_DECLASS_REDACT.pdf` | Related chain: PDB wording vs. broader 45-day report |
| `EMAIL_RE For IC coord by Oct 7 2020  7OCT2020 DECLASS REDACTED.pdf` | Coord on NIC alternative analysis on China/election |
| `EMAIL_RE Please coord by COB 9.1 - 4 country election security graphic 03SEP2020_...pdf` | Long coord on four-country graphic; confidence/preference language debates |
| `EMAIL_Everyone's favorite topic 23DEC2021 - DECLASS_REDACTED.pdf` | Same NIO-Cyber consistency critique (also in vote-count set) |

#### FBI Albany

| Document | About (one line) |
|----------|------------------|
| `FBI_ALBANY_IIR_PROVIDED_TO_CHAIRMAN GRASSLEY .pdf` | **Unevaluated** IIR: alleged PRC fraudulent U.S. driver licenses / mail-in votes for Biden—not finally evaluated intel |
| `Tasking_3_AlbanyBriefingHandout_...RELEASE MARKED.pdf` | Large internal review/handout package around Albany IIR (metrics, org charts, trackers) |

**Also:** `Chinas-Acquisition-and-Exploitation-of-American-Voter-Data.zip`, `__MACOSX/`

---

### 3.3 michigan — Muskegon / Michigan registration investigation

#### Case opening, timeline, closure

| Document | About (one line) |
|----------|------------------|
| `0000001 - RELEASE MARKED.pdf` | Opening EC (16 Mar 2021): full investigation 56D-DE-3407960 |
| `FBIMichigan Four Year Case Timeline RELEASE MARKED.pdf` | Chronology Oct 2020–late 2024 (best single map of the case) |
| `265_0000001 - RELEASE MARKED.pdf` | Close letter (25 Sep 2025): leads exhausted; no prosecutable federal violation identified |
| `FBIMichigan 2021 Dont Want To Close Memo RELEASE MARKED.pdf` | Agent objects to closing (Nov 2021); cites fictitious-registration statutes |
| `GBI Strategies -RELEASE MARKED.pdf` | Jan 2022 agent push for fuller fraud theory before close |

#### Initial referral

| Document | About (one line) |
|----------|------------------|
| `FBIMichigan Orginal Muskego MSP Referral RELEASE MARKED.pdf` | Oct 2020 Muskegon clerk flags; ~8k–10k forms; MSP brief of FBI Election Team |

#### PIN guidance & declinations

| Document | About (one line) |
|----------|------------------|
| `PIN EDMI declination - RELEASE MARKED.pdf` | 2021 PIN scope: prepaid cards yes; pure registration fraud limited; WDMI non-pursuit |
| `PIN GBI Declination - RELEASE MARKED.pdf` | Nov 2021 PIN agrees no further action at that phase |
| `FBIMichigan Fraudulent Request Memo2 RELEASE MARKED.pdf` | Feb 2023 PIN full-GJ on fabricated / multi-signature apps; 20-app sample results |
| `FBIMichigan PIN2023 Delay Memo - RELEASE MARKED.pdf` | Oct 2023: delay ~100 canvasser interviews past Nov 2023 local election |

#### Database / sample analysis

| Document | About (one line) |
|----------|------------------|
| `FBIMichigan Fake Voter Memo 1 RELEASE MARKED.pdf` | Sample form: no matching person (Mar 2022) |
| `FBIMichigan Fake Voter Memo 2 RELEASE MARKED.pdf` | Second sample fictitious form analysis |
| `FBIMichigan Fake Voter 3 Memo RELEASE MARKED.pdf` | Third sample; address does not exist (May 2022) |
| `FBIMichigan Fraudulent Registration Applications 91 of 107 ...pdf` | 91/107 apps no person hit; 16 real, 4 signature match (May 2023) |
| `Voter Fraud Spreadsheet - RELEASE MARKED.pdf` | Cover email for person-check spreadsheet (Apr 2023) |

#### Witness / canvasser FD-302s

| Document | About (one line) |
|----------|------------------|
| `196 - RELEASE MARKED.pdf` | Canvasser: pay, van drops; denies personal fraud; Biden flier notes |
| `233 - RELEASE MARKED.pdf` | Canvasser: storefronts, quotas; suspects others forged |
| `FBIMichigan Witness Interview Widespread Fake Registrations ...pdf` | Detailed: alleged supervisor instruction to invent data; ~100 fakes claimed |
| `FBIMichigan Witness Interview Memo Paid By Registration Others Falsified ...pdf` | Paid by volume; heard others falsified |
| `FBIMichigan Witness Interview Memo Probably Forged Memos ...pdf` | Thinks he “probably” forged; others faked signatures |
| `FBIMichigan Witness Interview Memo Other States ...pdf` | Instructed to make up phones/DOBs; other offices mentioned |
| `FBIMichigan Witness Interview Memo Pot For Registrations ...pdf` | Knew others traded pot/money for registrations |
| `FBIMichigan Witness Interview Memo Gift Cards Suppress Trump ...pdf` | Office clerk (2025): structure/pay; personal belief about Trump suppression |
| `FBIMichigan Worker Interview Sit In Car Fake Registrations ...pdf` | Sat in car listing friends/relatives; paid hourly ~1 week |

#### Related complaint

| Document | About (one line) |
|----------|------------------|
| `FBIMichigan Voter Confirms She Did Not Register But Got Ballot ...pdf` | Southfield tip (2020/2021): registered without consent; separate from Muskegon core |

**Also:** `Michigan-Voter-Registration-Investigation.zip`, `__MACOSX/`

---

### 3.4 alien — Noncitizens on state voter rolls

| Document | Type | About (one line) |
|----------|------|------------------|
| `Alien Voter Registration Summary.pdf_Redacted.pdf` | 1-page DHS-oriented brief | “Preventing Alien Voting”: investigations; 25k+ noncitizens cited in 4 non-SAVE states; SAVE results (400k+ deceased, 28k+ noncitizens among 68M+ records) |
| `Voter Registration Database Threats - FINAL.pdf` | 11-page unclassified report (Jul 2026) | VRDB threat overview: breach history, absentee/alter-delete exploitation, phishing/DDoS/ransomware prep, PII from non-election breaches |

**Also:** `Noncitizens-on-State-Voter-Rolls.zip`, `__MACOSX/`

---

## 4. Overview markdown files (meta-indexes)

These are the human-written navigational indexes already present in each folder (the sources for this aggregation):

| Path | Role |
|------|------|
| [`vote-count/OVERVIEW.md`](vote-count/OVERVIEW.md) | Layout + 8 document summaries + packaging notes |
| [`china/CONTENTS_OVERVIEW.md`](china/CONTENTS_OVERVIEW.md) | Category counts, file tables by theme, thematic relationship map |
| [`michigan/FILE_INDEX.md`](michigan/FILE_INDEX.md) | Case narrative arc, grouped file summaries, quick-reference table |
| [`alien/FOLDER_SUMMARY.md`](alien/FOLDER_SUMMARY.md) | Two-PDF inventory, section breakdown of VRDB report, how documents relate |

---

## 5. Document counts (approximate)

| Collection | Substantive PDFs (approx.) | Zip + macOS packaging |
|------------|---------------------------:|----------------------|
| vote-count | 8 | Yes |
| china | ~23 | Yes |
| michigan | 25 | Yes |
| alien | 2 | Yes |
| **Total** | **~58** | 4 packages |

*Overlaps:* NICA foreign threats (Aug 2020), CIA WIRe Summer 2020, and the Dec 2021 “Everyone’s favorite topic” email appear in both `vote-count` and `china` releases.

---

*This aggregated TOC is a neutral navigation aid only. It does not restate classified judgments beyond the released texts, does not evaluate reliability of underlying reporting, and does not restore redacted names or identifiers.*
