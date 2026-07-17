# Noncitizens on State Voter Rolls — Folder Summary

## Table of Contents

1. [Overview](#overview)
2. [File Inventory & Summaries](#file-inventory--summaries)
   - [4. Noncitizens on State Voter Rolls/](#4-noncitizens-on-state-voter-rolls)
     - [Alien Voter Registration Summary.pdf_Redacted.pdf](#alien-voter-registration-summarypdf_redactedpdf)
     - [Voter Registration Database Threats - FINAL.pdf](#voter-registration-database-threats---finalpdf)
   - [Noncitizens-on-State-Voter-Rolls.zip](#noncitizens-on-state-voter-rollszip)
   - [__MACOSX/](#__macosx)
3. [How the Documents Relate](#how-the-documents-relate)

---

## Overview

This folder holds DHS-related materials on **noncitizen voter registration** and **threats to statewide voter registration databases**. The core content is two PDFs under `4. Noncitizens on State Voter Rolls/`, plus a zip archive of the package and macOS metadata left from unpacking.

---

## File Inventory & Summaries

### 4. Noncitizens on State Voter Rolls/

Primary document folder for this package.

#### Alien Voter Registration Summary.pdf_Redacted.pdf

| Field | Detail |
|-------|--------|
| **Type** | 1-page redacted PDF (letter size) |
| **Theme** | Noncitizen registration / “Preventing Alien Voting” |

**Brief summary:** A DHS-oriented one-pager titled *Preventing Alien Voting*. It reports that DHS has opened investigations into noncitizen voting and registration; that review of public voter files from states **not** using the SAVE system found large numbers of noncitizens illegally registered (cited as over **25,000** in four states: **California, Pennsylvania, New Jersey, and Nevada**); and that those states have been notified, with work expanding to more states and coordination with DOJ under NVRA and HAVA.

It also highlights states that **do** use DHS SAVE: as of **June 22, 2026**, **25** states had run **68+ million** registration records through SAVE, identifying **400,000+** deceased registrants and **28,000+** noncitizens who illegally registered. It notes USCIS Memoranda of Agreement for SAVE use, and states that court action (Judge Sparkle Sooknanan) suspended many SAVE enhancements pending appeal. The piece frames a contrast between states that use verification tools and those characterized as having more noncitizens on the rolls after open-border policies. Layout/figures appear redacted or partially stripped in this file.

#### Voter Registration Database Threats - FINAL.pdf

| Field | Detail |
|-------|--------|
| **Type** | 11-page unclassified report (Word → PDF; dated **July 2026**) |
| **Theme** | Cyber/security threats to statewide voter registration databases (VRDBs) |

**Brief summary:** An unclassified threat overview for state and local election officials on **Statewide Voter Registration Databases (VRDBs)** as targets for foreign and domestic actors. It argues that successful breaches and exposure of PII used for voter verification are often minimized, and that realistic threat assessment is needed so officials can harden systems and limit exploitation of stolen data (e.g., fraudulent absentee ballots, registration changes, mass add/delete of registrants).

**Structure and contents by section:**

| Section | Contents |
|---------|----------|
| **Executive Summary** | Declassified material on Chinese breaches of state voter systems before 2020; decade of attempts against all 50 states, confirmed successes in at least 20; call for better defenses and candid threat communication. |
| **History of Breaches** | Timeline of incidents (~2016–2023): Russian SQL/exploitation and theft of voter data; Riverside County party-affiliation changes via stolen PII; vendor software compromise; probes of all 50 states; Arizona/Illinois breaches; Kennesaw State exposure of ~7M Georgia records; Chinese infrastructure/PII targeting; Iranian IRGC attempts (success in at least one state); pro-Russian DDoS; PRC scanning/collection of public voter data; New Hampshire vendor/offshoring incident (Russia-connected config; fixed before deploy). |
| **Potential Avenues for Exploitation** | **Absentee ballots** — stolen DL/SSN/signature data can support large-scale ballot requests years after a breach. **Altering/deleting registrants** — change address, party, or delete records via online update systems using compromised identity data; scale can disenfranchise voters with limited detection. |
| **Preparedness / Defense** | Regular offline backups; paper pollbook fallbacks; incident response and continuity plans. |
| **Cybersecurity Incident Prep** | Guidance on **phishing** (MFA, least privilege, DMARC, staff training), **DDoS** (provider contracts, redundancy, alternate comms), and **ransomware** (patching, segmentation, EDR, .gov, MDBR, offline encrypted backups, IR testing). |
| **Data Breaches Generally** | Non-election PII breaches (e.g., large credit-reporting, PLA-linked, background-check ~2.9B records, insurance ~22.65M) that still supply data used for voter ID and absentee requests; dark-web availability; Russia/China cybercrime threat ranking. |
| **Conclusion** | VRDBs as foundation of the voting system; urge MFA, monitoring, and DHS/CISA collaboration; points to CISA election cybersecurity toolkit. |
| **References** | Endnotes with DOJ, CISA, Senate intel, media, and DHS source links. |

---

### Noncitizens-on-State-Voter-Rolls.zip

| Field | Detail |
|-------|--------|
| **Type** | Zip archive (~565 KB) |
| **Role** | Source package for this folder set |

**Brief summary:** Compressed archive that appears to be the delivery package for the “Noncitizens on State Voter Rolls” materials (the `4. Noncitizens on State Voter Rolls/` folder and associated macOS metadata). Useful as a portable backup of the same PDFs.

---

### __MACOSX/

| Field | Detail |
|-------|--------|
| **Type** | macOS resource-fork / metadata directory |
| **Role** | Artifacts from unzipping on or for macOS |

**Brief summary:** Not substantive content. Contains Apple double-fork files (e.g. `._*.pdf`, `._.DS_Store`) created when the archive was packed or unpacked on a Mac. Safe to ignore for analysis; can be deleted if only the PDFs are needed.

---

## How the Documents Relate

| Document | Lens | Practical focus |
|----------|------|-----------------|
| **Alien Voter Registration Summary** | Eligibility / noncitizen registration on rolls | SAVE usage vs. non-use; counts of noncitizens/deceased; investigations and state notifications |
| **Voter Registration Database Threats** | Cybersecurity / data integrity of the systems that hold the rolls | Breach history, exploitation paths, and operational mitigations for election officials |

Together they frame two sides of voter-roll risk: **who is on the rolls** (citizenship/eligibility checks) and **how roll systems and data can be attacked or abused** (cyber and identity-based exploitation).
