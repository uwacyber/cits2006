# Week 5: Essential Eight and ASD Essentials

## Introduction

The Essential Eight is the Australian Signals Directorate's (ASD's) baseline of eight mitigation strategies. **ASD is replacing it with ASD Essentials**, a framework of outcomes with chapters for enterprise IT, operational technology and cloud. ASD will advise on the transition timeline "in due course". Until then the Essential Eight stays current: ASD advises organisations to continue their uplift programs, and existing obligations (for example, the Commonwealth's Protective Security Policy Framework requires its agencies to reach Maturity Level 2) and supplier assessments still use it. An assessor needs both: the Essential Eight for what is asked today, and ASD Essentials for what replaces it.

Each Essential Eight strategy has maturity levels:
- **ML1** resists opportunistic attackers using commodity tools;
- **ML2** resists attackers who invest more effort, for example phishing, bypassing weak MFA and hunting for privileged accounts;
- **ML3** resists adaptive attackers;
- **ML0** means ML1 is not met.

In this activity you are the assessor. You'll read an evidence pack from a small firm, decide the maturity level each strategy has actually reached, recommend what to fix first, and then rate the same evidence through ASD Essentials. You will:
1. rate each of the eight strategies at ML0, ML1 or ML2, citing the evidence and the requirement (Task 1);
2. give the overall picture and the top three fixes (Task 2);
3. rate the same evidence through ASD Essentials, and find where the two frameworks disagree (Task 3).

Week 5 has no Friday workshop (it is a public holiday), so this activity is the week's hands-on work. It isn't marked, but week 5 content is in scope for [Lab Quiz 1](../cits2006-assessments/in-class-assessments.md).

**Work in pairs or threes.** Split the evidence between you to read, but decide every rating together.

**Timing.** Read [What the levels feel like](#what-the-levels-feel-like) before the lab. In the lab, about 100 minutes in all. Tasks 1 and 2 take about 75 minutes, including 10 minutes to read the scenario and the requirements card and a 10-minute class debrief. Task 3 takes about 25 minutes.

## What the levels feel like

Read this before the lab. A maturity level is a list of requirements, but each one changes someone's working day. The tables follow three people through ML0 to ML3. Each column includes everything to its left unless it says otherwise. ML0 shows a firm that meets almost nothing at ML1; one unmet ML1 requirement is also ML0. Examples in brackets illustrate a requirement; ASD doesn't name products.

### A staff member

| | ML0 | ML1 | ML2 | ML3 |
|---|---|---|---|---|
| **Signing in** | A password, everywhere | MFA for email, cloud and other online services that hold the firm's data (an authenticator app is enough); a password for the laptop | Phishing-resistant MFA (a passkey or security key) for online services and to sign in to work systems | Phishing-resistant MFA for data repositories too (file shares, databases) |
| **Running software** | Installs and runs anything | Can't run programs from Downloads or other user folders; new software goes through IT | The approved-only rule covers every folder, not just user folders | Unapproved drivers are blocked too |
| **Office, PDFs and the web** | Macros in emailed files run; web ads load; browser settings are the user's | Macros off unless the job needs them; macros in internet files blocked; no web ads or Java; browser security settings locked | Office and PDF readers can't start other programs; embedded OLE packages don't open; Office and PDF security settings locked | Only vetted macros run (signed by a trusted publisher, in a Trusted Location, or sandboxed); PowerShell is restricted (Constrained Language Mode), which developers and power users notice |
| **Updates** | When someone gets to it | Browser, Office, email and PDF updates within 2 weeks | Every other application updated within a month | Critical or exploited flaws in the browser, Office, email and PDF apps and in the laptop's operating system fixed within 48 hours: a restart can be asked for any day |
| **Backups** | Can open, change or delete the backup share | Can't see colleagues' backups or change any backup | As ML1 | Can't open even their own backups: a restore is a request to IT |

### An administrator

| | ML0 | ML1 | ML2 | ML3 |
|---|---|---|---|---|
| **Accounts** | One account for email, web and admin work | A separate admin account used only for admin work, with no email or web; access checked when first requested | Admin sign-in needs phishing-resistant MFA; admin access lapses after 12 months unless revalidated, and after 45 days unused | Rights only for what the duty needs, granted just in time for a task and then removed |
| **Where admin work happens** | On the everyday laptop | In a separate admin environment (a separate device or virtual machine) | Through jump servers; the admin environment can't be a virtual machine inside the everyday desktop | From a Secure Admin Workstation; admin accounts can't sign in to everyday desktops, and everyday accounts can't sign in to admin environments |
| **Passwords and credentials** | The same local administrator password on every machine | No ML1 requirement: a shared local administrator password can survive ML1 | Break-glass, local administrator and service account passwords long, unique, unpredictable and managed | Credential protection turned on (Credential Guard, LSA protection, memory integrity) |
| **Being watched** | Admin actions aren't recorded | No ML1 logging requirement | Admin sign-ins and changes to admin accounts and groups centrally logged, and the logs protected from change | As ML2, with logs from every server and workstation analysed promptly |

### The IT and security team

| | ML0 | ML1 | ML2 | ML3 |
|---|---|---|---|---|
| **Knowing what's there** | No inventory | Automated asset discovery at least fortnightly; vulnerability scans daily for online services and internet-facing systems, weekly for office, browser, email, PDF and security products, fortnightly for other operating systems | Other applications scanned fortnightly | Drivers and firmware scanned fortnightly |
| **Patching** | When something breaks | Online services and internet-facing systems within 48 hours if critical or exploited, else 2 weeks; office and browser products within 2 weeks; workstation operating systems within a month; unsupported products removed | Other applications within a month | 48 hours for critical or exploited flaws in office and browser products, every operating system, drivers and firmware; operating systems on the latest or previous release |
| **Approving and checking** | Says yes to requests | Validates admin access requests; writes application control rules; decides who needs macros | Revalidates admin access yearly; reviews application control rules at least yearly; runs Microsoft's blocklist | Vets and signs macros; reviews trusted publishers yearly; grants just-in-time admin rights |
| **Watching and responding** | Hears about incidents from users | No logging requirement | Centrally logs MFA, admin, application control, PowerShell and command-line events; analyses internet-facing server logs; reports incidents to the CISO and to ASD; runs the incident response plan | Analyses logs from every workstation and server promptly: in practice, a security operations function |
| **Backups** | Backups run but are never restored | Backups by business criticality, kept securely, restorable to a common point in time, and the restore tested in disaster recovery exercises | Other admins can't open or delete backups either | Not even backup administrators can change or delete a backup during its retention period |

Read across a row and the pattern shows: each level costs the staff member some convenience and the team more work, and takes away an easy path for an attacker. Higher levels need people and time, not only products.

## The scenario

Wirra Bend Engineering is a fictional 40-person structural engineering firm with one office. It has:
- 38 Windows 11 workstations, 9 of them CAD workstations for the drafting team;
- two domain controllers (DC01, DC02), a file server (FS01) that holds the CAD vault, an on-site backup server (BKP01), and an internet-facing server (WEB01) that runs a **client portal**, a commercial web application where clients download drawings;
- switches and wireless access points on the office network;
- Microsoft 365 for email and documents, a cloud accounting and payroll service, and a VPN for remote staff.

An external IT contractor runs IT. The office manager does day-to-day user and printer set-up.

A prospective government client asks its suppliers to self-assess against the Essential Eight. The managing director believes the firm is "at least Maturity Level One across the board" and has asked you to check before anything is signed. They have also heard that the Essential Eight is being replaced, and want to know whether the work will be wasted. **ML3 is out of scope**: assess ML1 and ML2 only.

## Setup

Open each item from the table, or download the whole pack into one folder:

```
mkdir e8-evidence && cd e8-evidence
for f in ev1-patch-report ev2-mfa-configuration ev3-risk-register ev4-admin-account-review \
         ev5-application-control ev6-office-macro-settings ev7-browser-hardening \
         ev8-backup-and-restore-log ev9-interview-notes; do
  curl -LO https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/$f.txt
done
```

| Item | What it is | Start with it for |
|---|---|---|
| [EV1](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev1-patch-report.txt) | Patch policy extract, scan schedule and patch history | Patch applications; patch operating systems |
| [EV2](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev2-mfa-configuration.txt) | MFA configuration export | Multi-factor authentication |
| [EV3](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev3-risk-register.txt) | Risk register extract | Any strategy it mentions |
| [EV4](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev4-admin-account-review.txt) | Privileged account review | Restrict administrative privileges |
| [EV5](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev5-application-control.txt) | Application control policy and deployment status | Application control |
| [EV6](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev6-office-macro-settings.txt) | Office macro settings and attack surface reduction rules | Restrict Microsoft Office macros; user application hardening |
| [EV7](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev7-browser-hardening.txt) | Browser hardening and logging settings | User application hardening |
| [EV8](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev8-backup-and-restore-log.txt) | Backup jobs, repository permissions and restore tests | Regular backups |
| [EV9](https://github.com/uwacyber/cits2006/raw/live/cits2006-labs/files/e8-evidence/ev9-interview-notes.txt) | Interview notes: managing director, office manager, IT contractor | All strategies |

## How to decide a level

ASD's *Essential Eight Assessment Process Guide* sets the rule:
- A strategy reaches a maturity level only if **every** requirement at that level, and at each level below it, is effective, or is covered by an approved alternate control.
- One requirement that is missing or not effective means the level can't be claimed. A control that is configured but not enforced (for example, a policy that only logs what it would have blocked) is not effective.
- A risk acceptance is not an alternate control. A strategy that relies on a risk acceptance, or on insurance, instead of its controls is at ML0.

Two habits of good assessors:
- **Rate from the artefacts.** Interviews tell you where to look. Where an interview and an artefact disagree, believe the artefact, and record the disagreement as a finding.
- **Read the timeframes exactly.** They depend on the type of asset, the severity, whether an exploit exists, and the level.

Write each finding as a level, the requirement that decides it, and the evidence. An example from a different firm:

> **Restrict administrative privileges: ML0.** RA1.3 is not met: the account export (row 3) shows the administrator account has a mailbox and is used to browse the web. ML1 can't be claimed, so ML2 is not assessed.

## Requirements card

Summarised from the *Essential Eight Maturity Model (November 2023)*. The labels (PA1.1 and so on) are for this activity only; ASD doesn't number the requirements this way. Requirements are cumulative: ML2 includes everything at ML1. The model has the exact wording and more detail (at ML2, several strategies also require event logging), so open it when a requirement is unclear.

### Patch applications

**ML1**
- **PA1.1** An automated method of asset discovery is used at least fortnightly.
- **PA1.2** A vulnerability scanner with an up-to-date vulnerability database is used.
- **PA1.3** Online services are scanned for missing patches at least daily.
- **PA1.4** Office productivity suites, web browsers and their extensions, email clients, PDF software and security products are scanned for missing patches at least weekly.
- **PA1.5** Online services are patched within 48 hours of release if the vulnerability is critical or a working exploit exists, and otherwise within 2 weeks.
- **PA1.6** Office productivity suites, web browsers and their extensions, email clients, PDF software and security products are patched within 2 weeks of release.
- **PA1.7** Online services, and the products in PA1.4, that their vendors no longer support are removed.

**ML2** adds:
- **PA2.1** Other applications are scanned for missing patches at least fortnightly.
- **PA2.2** Other applications are patched within 1 month of release.

### Patch operating systems

**ML1**
- **PO1.1** An automated method of asset discovery is used at least fortnightly.
- **PO1.2** A vulnerability scanner with an up-to-date vulnerability database is used.
- **PO1.3** Operating systems of internet-facing servers and network devices are scanned at least daily; those of workstations and internal servers and network devices at least fortnightly.
- **PO1.4** Operating systems of internet-facing servers and network devices are patched within 48 hours of release if the vulnerability is critical or a working exploit exists, and otherwise within 2 weeks.
- **PO1.5** Operating systems of workstations and internal servers and network devices are patched within 1 month of release.
- **PO1.6** Operating systems that their vendors no longer support are replaced.

**ML2:** no additional requirements. The ML1 requirements still apply; ML3 tightens them.

### Multi-factor authentication

**ML1**
- **MFA1.1** Users of the organisation's own online services that hold its sensitive data use MFA.
- **MFA1.2** Users of third-party online services that hold the organisation's sensitive data use MFA.
- **MFA1.3** Users of other third-party online services use MFA where it is available.
- **MFA1.4** Customers of online customer services that hold sensitive customer data use MFA.

**ML2** adds:
- **MFA2.1** Privileged users of systems use MFA.
- **MFA2.2** Unprivileged users of systems use MFA.
- **MFA2.3** MFA for online services and for systems is phishing-resistant.
- **MFA2.4** Online customer services offer customers a phishing-resistant MFA option.
- **MFA2.5** MFA events are logged.

### Restrict administrative privileges

**ML1**
- **RA1.1** Requests for privileged access are validated when first requested.
- **RA1.2** Privileged users have a dedicated privileged account, used only for duties that need privileged access.
- **RA1.3** Privileged accounts are prevented from accessing the internet, email and web services.
- **RA1.4** Privileged users use separate privileged and unprivileged operating environments.

**ML2** adds:
- **RA2.1** Privileged access is disabled after 12 months unless it is revalidated.
- **RA2.2** Privileged access is disabled after 45 days of inactivity.
- **RA2.3** Administrative activities are conducted through jump servers.
- **RA2.4** Credentials for break-glass, local administrator and service accounts are managed (for example, long, unique and kept securely).
- **RA2.5** Privileged access and changes to privileged accounts are logged.

### Application control

**ML1**
- **AC1.1** Application control is implemented on workstations.
- **AC1.2** It is applied to user profiles and temporary folders used by operating systems, web browsers and email clients.
- **AC1.3** It restricts executables, software libraries, scripts, installers, compiled HTML, HTML applications and control panel applets to an organisation-approved set.

**ML2** adds:
- **AC2.1** Application control is implemented on internet-facing servers.
- **AC2.2** It is applied to all locations, not only user profiles and temporary folders.
- **AC2.3** Microsoft's recommended application blocklist is implemented.
- **AC2.4** Application control rulesets are validated at least annually.
- **AC2.5** Allowed and blocked executions are logged.

### Restrict Microsoft Office macros

**ML1**
- **OM1.1** Macros are disabled for users who don't have a demonstrated business requirement.
- **OM1.2** Macros in files originating from the internet are blocked.
- **OM1.3** Macro antivirus scanning is enabled.
- **OM1.4** Users can't change macro security settings.

**ML2** adds:
- **OM2.1** Macros are blocked from making Win32 API calls.

### User application hardening

**ML1**
- **UH1.1** Internet Explorer 11 is disabled or removed.
- **UH1.2** Web browsers don't process Java from the internet.
- **UH1.3** Web browsers don't process web advertisements from the internet.
- **UH1.4** Users can't change web browser security settings.

**ML2** adds:
- **UH2.1** Office productivity suites, web browsers and PDF software are hardened: for example, Office applications can't create child processes or activate OLE packages.
- **UH2.2** PowerShell and command-line process creation events are logged.

### Regular backups

**ML1**
- **RB1.1** Backups of data, applications and settings are performed and retained in line with business criticality and business continuity requirements.
- **RB1.2** Backups are synchronised so that they can be restored to a common point in time.
- **RB1.3** Restoration to a common point in time is tested as part of disaster recovery exercises.
- **RB1.4** Unprivileged accounts can't access backups that belong to other accounts.
- **RB1.5** Unprivileged accounts can't modify or delete backups.

**ML2** adds:
- **RB2.1** Privileged accounts (other than backup administrator accounts) can't access backups that belong to other accounts.
- **RB2.2** Privileged accounts (other than backup administrator accounts) can't modify or delete backups.

## Task 1: Rate each strategy

About 40 minutes. For each of the eight strategies:
1. Go through the ML1 requirements. For each one, find the evidence item and line that shows it is met or not met. If nothing in the pack shows it, it is not met: a level can't be claimed on trust.
2. If every ML1 requirement is met, do the same for ML2.
3. Record the level and the requirement(s) that decide it.

Copy this table into your notes:

| Strategy | Level | Requirement(s) that decide it | Evidence (item and line) |
|---|---|---|---|
| Patch applications | | | |
| Patch operating systems | | | |
| Multi-factor authentication | | | |
| Restrict administrative privileges | | | |
| Application control | | | |
| Restrict Microsoft Office macros | | | |
| User application hardening | | | |
| Regular backups | | | |

**Questions.**
- Which of your ratings turned on something that was configured but not enforced?
- Where did an interview disagree with an artefact? Which did you believe, and why?
- Find at least two items that look like failures but are not, at ML1 or ML2. What would change at ML3?

## Task 2: Overall picture and priorities

About 15 minutes.
1. What single maturity level would you report for Wirra Bend as a whole? Explain why one number is less useful to the managing director than your eight ratings.
2. The managing director says: "We have cyber insurance, so ransomware is covered." Reply in two or three sentences.
3. Choose the **top three** remediation priorities. For each, give:
   - the gap (strategy and requirement);
   - the fix, in a sentence;
   - why it comes before the others: how exposed the system is, what an attacker would gain, and the cost and effort of the fix.

Write the priorities for the managing director: plain language, one short paragraph each. Then compare your three with another group's and resolve any difference.

## Task 3: The same evidence through ASD Essentials

About 25 minutes. ASD Essentials replaces the Essential Eight's fixed controls with outcomes. Each chapter has **principles** (the outcomes), **actions** that achieve them, and **domains** that say where the actions apply. The enterprise IT chapter has eight domains:
- two capability domains, which apply in every phase:
  - **Governance and culture**: policies, risk management, roles and security culture;
  - **Visibility and response**: detecting, analysing and responding to cyber security events and incidents;
- six technical domains in three priority phases:
  - phase 1: **Boundary services** (gateways at network boundaries, including internet-facing services and edge devices) and **Identity services** (directories, authentication and authorisation services, credential stores);
  - phase 2: **Critical processes and services** (the core processes and services the organisation exists to deliver) and **Privileged environments** (the systems, services and accounts used for privileged and administrative work);
  - phase 3: **Business systems** (systems that support day-to-day operations) and **User devices** (workstations and other endpoints people use).

The phases set the order of work; they are not a rating. Each action is rated in each domain on four tiers: not assessed, not effective, partially effective and fully effective. A principle takes the **lowest** rating among its actions, so, as with a maturity level, one weak action holds it down. There are no target maturity levels, and ASD states that maturity ratings "do not automatically translate into effectiveness ratings". The evidence carries over; the rating is made afresh.

1. Map each evidence item (EV1–EV9) to one or more domains.
2. Give each domain a tier, with a one-line reason. (ASD rates each action in each domain; one tier per domain is a first pass.) Where the pack has no evidence for a domain, say "not assessed" rather than guess.
3. Find at least two places where a Task 1 rating does not translate: for example, a strategy at ML2 whose domain is not fully effective, or a strategy at ML0 whose domain is partially effective.
4. Does the phase order change your top three from Task 2? Why or why not?
5. The managing director asks whether the Essential Eight work will be wasted. Reply in two or three sentences.

The domain descriptions are in *ASD Essentials for enterprise IT* and *Transitioning from the Essential Eight*, on [cyber.gov.au](https://www.cyber.gov.au/essentials).

## Going further

Portfolio activities E1 and B8 use the same method on your own devices, or (with written permission) on a club or small business. See [Portfolio](../cits2006-assessments/portfolio.md).

## Summary

- A maturity level is all or nothing: one requirement that is not met stops it.
- Each level changes how people work: how they sign in, what they can run, and what the IT and security team does every week.
- Configured is not the same as effective. Check what is enforced, and where.
- A risk acceptance records a decision. It doesn't reduce the risk.
- Timeframes depend on the asset, the severity, the exploit status and the level. Read them exactly.
- A profile across the eight strategies tells an organisation more than one number.
- ASD is replacing the Essential Eight with ASD Essentials. Until ASD sets the timeline, the Essential Eight is what obligations ask for.
- ASD Essentials rates outcomes in each domain. A maturity level doesn't convert into an effectiveness rating, but the evidence behind it carries over.

## References

- ASD, [Essential Eight Maturity Model (November 2023)](https://www.cyber.gov.au/sites/default/files/2025-03/Essential%20Eight%20maturity%20model%20%28November%202023%29.pdf).
- ASD, [Essential Eight Assessment Process Guide](https://www.cyber.gov.au/sites/default/files/2025-03/Essential%20Eight%20assessment%20process%20guide%20%28October%202024%29.pdf).
- ASD, [ASD Essentials](https://www.cyber.gov.au/essentials): *ASD Essentials for enterprise IT* and *Transitioning from the Essential Eight*.
- ASD, [ASD Essentials: frequently asked questions](https://www.cyber.gov.au/essentials/publication/frequently-asked-questions).
