# Eramba GRC Risk Assessment — PCI DSS MFA Case Study (PaySecure)

**By Kimberly Moses** · [LinkedIn](https://www.linkedin.com/in/kimberly-moses-05aa7587) · [GitHub](https://github.com/kimberlymoses-cloud)

> Hands-on GRC class project (ThinkCloudly IT Auditing & GRC) using the open-source **Eramba** GRC platform. *PaySecure Financial Services Inc. is a fictional company created for this case study; this was a training project, not employment.*

## Overview

PaySecure Financial Services Inc. is a U.S.-based payment processor that stores, processes, and transmits cardholder data through an internal, AWS-hosted production application — the **PaySecure Payment Gateway** — used by IT administrators, finance, and payment operations staff.

The GRC team set out to verify whether **Multi-Factor Authentication (MFA)** was properly implemented for employees accessing systems inside the **Cardholder Data Environment (CDE)**, measured against **PCI DSS v4.0.1** (notably Requirements **8.4 and 8.5** on MFA).

## My Role — Level 2 GRC Analyst (Risk Analyst)

Working in a four-level GRC workflow, I performed the **Level 2** responsibilities:

- **Validated evidence** collected by the Level 1 analyst during the walkthrough with the IT Security team
- **Identified and documented control gaps** from six evidence records
- **Created risk register entries in Eramba** (Asset Risks) with risk, threat, and vulnerability descriptions and tags
- **Performed quantitative risk assessment** — likelihood × impact scoring for inherent risk
- **Selected treatment (Mitigate)**, linked internal controls, policy, and project, and scored **residual risk** after treatment

### Four-level workflow used in this project

| Level | Role | Responsibility |
|---|---|---|
| 1 | GRC Analyst 1 — First Line | Walkthroughs, evidence collection, initial gap identification |
| **2** | **GRC Analyst 2 — Risk Analyst (my role)** | **Evidence validation, risk registration, quantitative assessment** |
| 3 | Mid-Level GRC Manager | Qualitative review, risk response strategy, control selection |
| 4 | Senior GRC Manager / CISO / Risk Committee | Final approval, residual risk acceptance, oversight |

Flow: Evidence Collection → Evidence Validation → Risk Register → Risk Assessment → Management Discussion → Risk Response Strategy → Control Design → Senior Approval → Implementation → Monitoring → Residual Risk Review.

## Evidence Reviewed

Six evidence records from the Level 1 walkthrough (reporting period 01–15 December 2026):

1. **MFA configuration sheet** — MFA only partially enabled for employees; not enabled for all administrators; no exemption list; no record of last configuration review
2. **MFA authentication logs** — successful logins recorded with MFA **not triggered** (bypass), including a privileged account
3. **User MFA enrollment report** — **4 accounts not enrolled**, including a privileged database administrator
4. **Privileged user access list** — **3 of 5 privileged accounts** (Database Admin, IT Support, Cloud Admin) had administrative access **without MFA**
5. **MFA policy** — CDE access only partially defined; enrollment, exception approval, periodic review, and escalation procedures not documented
6. **Failed authentication report** — repeated failures (up to 8 attempts) with **no investigation records**

## Risks I Registered in Eramba

### Risk 1 — Inadequate Multi-Factor Authentication (MFA) Implementation

**Risk:** PaySecure may face unauthorized access to its Cardholder Data Environment due to incomplete MFA implementation, privileged accounts without MFA, insufficient monitoring of authentication failures, and gaps in MFA enrollment and policy enforcement — exposing sensitive payment information.

**Threats:** External attackers using stolen employee credentials; malicious insiders misusing privileged accounts; exploitation of weak authentication processes.

**Weaknesses:** MFA not enabled for all employees and privileged accounts; repeated authentication failures not investigated or monitored; enrollment, exception handling, and periodic review procedures insufficiently documented.

### Risk 2 — Internal Network Security Vulnerabilities

**Risk:** PaySecure may face unauthorized network access, exploitation of known vulnerabilities, and potential exposure of cardholder data due to outdated security patches, unresolved vulnerabilities, excessive firewall permissions, active accounts belonging to former employees, and insufficient network segmentation evidence.

**Threats:** External attackers exploiting unpatched servers; malicious insiders misusing excessive network permissions; cybercriminals exploiting weak segmentation to reach the CDE.

**Weaknesses:** Multiple critical and high vulnerabilities unresolved on internal servers; firewall rules and user access permissions not properly reviewed; security patches delayed; network segmentation testing evidence unavailable.

**Threat tags applied in Eramba:** Remote Exploit, Abuse of Service, Web Application Attack, Malware/Trojan Distribution, Viruses, Illegal Infiltration, DOS Attack, Brute Force Attack, Abuse of Privilege.

## Risk Scoring (Eramba)

For the Internal Network Security Vulnerabilities risk, I scored:

| Stage | Likelihood | Impact | Score | Rating |
|---|---|---|---|---|
| **Inherent risk** (before treatment) | High (3) — "happened before and could happen again" | High (3) — contractual or legal repercussions | **3 + 3 = 6** | 🔴 **Serious Risk** — requires frequent reviews and director acknowledgement |
| **Residual risk** (after treatment) | Low (1) | Low (1) | **1 + 1 = 2** | 🟢 **Low Risk** — risk can be accepted |

**Treatment selected: Mitigate** — linked in Eramba to internal control *Vulnerability Response Reviews*, policy *Vulnerability Management [Policy]*, and *GRC Projects*, with a next review date set.

## Screenshots

Risk registration in Eramba (Asset Risks):

![Risk entry — Internal Network Security Vulnerabilities](screenshots/01-risk-general.png)

![Threat and vulnerability tags and descriptions](screenshots/02-threat-vulnerability-tags.png)

![Inherent risk analysis — High/High, Serious Risk](screenshots/03-inherent-risk-analysis.png)

![Treatment — Mitigate, linked controls and policy](screenshots/04-treatment-mitigate.png)

![Residual risk after treatment — Low](screenshots/05-residual-risk.png)

## Tools & Frameworks

- **Eramba** (open-source GRC platform) — Asset Risk register, risk analysis and treatment
- **PCI DSS v4.0.1** — Requirements 8.4 / 8.5 (MFA for CDE and privileged access)
- Risk assessment methodology — inherent vs. residual risk, likelihood/impact scoring, Mitigate / Accept / Transfer / Avoid response strategies

## Skills Demonstrated

- Evidence validation and control gap analysis
- Risk identification, registration, and documentation (risk / threat / vulnerability)
- Quantitative risk scoring (likelihood × impact) and residual risk assessment
- Risk treatment planning and control/policy linkage in a GRC platform
- PCI DSS compliance concepts for cardholder data environments
- Privileged access and MFA control review

---

*Class project completed December 2026 as part of ThinkCloudly IT Auditing & GRC training. Company, users, and data are fictional case-study material.*
