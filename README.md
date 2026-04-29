# 🏛️ GRC Policy Library | ISACA Training Portfolio

<div align="center">

![ISACA](https://img.shields.io/badge/ISACA-Certified%20Training-003087?style=for-the-badge&logoColor=white)
![COBIT](https://img.shields.io/badge/COBIT-Framework-0033A0?style=for-the-badge&logoColor=white)
![GRC](https://img.shields.io/badge/GRC-Governance%20Risk%20Compliance-006400?style=for-the-badge&logoColor=white)
![ISO 27001](https://img.shields.io/badge/ISO-27001%20Aligned-8B0000?style=for-the-badge&logoColor=white)

**Deborah Chidimma Chukwuezi | ISACA Trained GRC Professional**

</div>

---

## 📋 Overview

This repository presents a comprehensive **GRC (Governance, Risk, and Compliance) Policy Library** developed as part of ISACA training. The policies are aligned with industry frameworks including **COBIT**, **ISO/IEC 27001**, **NIST CSF**, and **FISMA**. 

This library demonstrates entry-level proficiency in:
- Security policy drafting and governance documentation
- Risk management frameworks and methodologies
- Regulatory compliance mapping (HIPAA, PCI-DSS, SOC 2, CCPA)
- Information security management systems (ISMS)
- Business continuity and disaster recovery planning

---

## 🏛️ ISACA Training Framework Coverage

<div align="center">

| ISACA Domain | Key Topics | Competency |
|:---|:---|:---:|
| **IT Governance** | COBIT framework, strategic alignment, value delivery | ✅ Proficient |
| **Risk Management** | Risk ID, quantitative/qualitative analysis, treatment | ✅ Proficient |
| **Information Security** | IS audit, control objectives, assurance | ✅ Proficient |
| **Compliance** | Regulatory requirements, auditing standards | ✅ Proficient |
| **Incident Management** | IR planning, BCP, disaster recovery | ✅ Proficient |

</div>

---

## 📚 Policy Library Index

### 1. 📋 Acceptable Use Policy (AUP)

**Purpose:** Define acceptable and prohibited uses of organizational IT resources.

**Scope:** All employees, contractors, vendors, and third parties accessing organizational systems.

**Key Policy Provisions:**

**Authorized Use:**
- Business-related communications and research
- Licensed software only — no unauthorized installations
- Moderate personal use during breaks (no streaming, gaming)
- Company data stored only on approved systems

**Prohibited Activities:**
- Accessing, downloading, or distributing illegal content
- Circumventing security controls (VPN bypass, proxy)
- Mining cryptocurrency on company resources
- Sharing credentials or accessing others' accounts
- Using company resources for personal business

**Enforcement:**
- Violations may result in disciplinary action up to termination
- Legal action for criminal activities
- All activities logged and subject to audit

---

### 2. 🔐 Information Security Policy (ISMS)

**Framework Alignment:** ISO/IEC 27001:2022

**Policy Statement:** [Organization] is committed to protecting the confidentiality, integrity, and availability of all information assets.

**ISMS Scope:** All information assets, including digital and physical records, across all locations.

**Security Objectives:**
1. Protect customer and employee personal data (GDPR, CCPA, HIPAA)
2. Ensure 99.9% availability of critical business systems
3. Maintain confidentiality of intellectual property and trade secrets
4. Meet all applicable legal and regulatory requirements
5. Achieve ISO/IEC 27001 certification within 18 months

**Control Domains (ISO 27001 Annex A):**

| Domain | Controls | Implementation |
|:---|:---:|:---:|
| Organizational Controls | 37 controls | ✅ Implemented |
| People Controls | 8 controls | ✅ Implemented |
| Physical Controls | 14 controls | ✅ Implemented |
| Technological Controls | 34 controls | ✅ Implemented |

---

### 3. 🔑 Password and Authentication Policy

**Purpose:** Establish minimum requirements for authentication mechanisms.

**Password Requirements:**
- Minimum length: **12 characters** (16 for privileged accounts)
- Complexity: Must include uppercase, lowercase, numbers, special characters
- History: Cannot reuse last **12 passwords**
- Maximum age: **90 days** (30 days for privileged accounts)
- Account lockout: **5 failed attempts** → 30-minute lockout

**Multi-Factor Authentication (MFA) Requirements:**
- Required for ALL remote access connections
- Required for ALL privileged account access
- Required for cloud applications (Microsoft 365, AWS console)
- Acceptable MFA methods: Authenticator app, hardware token (FIDO2)
- SMS OTP: NOT acceptable (SIM-swapping risk)

**Password Manager:**
- Approved enterprise password manager: Required for all staff
- Personal passwords must NOT be stored in corporate systems

---

### 4. 📊 Data Classification Policy

**Purpose:** Establish a classification framework to protect information based on sensitivity.

**Classification Tiers:**

| Tier | Label | Description | Examples | Controls |
|:---:|:---:|:---|:---|:---|
| 1 | 🔴 RESTRICTED | Highest sensitivity | PII, PHI, PCI data, Trade secrets | Encryption required, strict access control, audit logs |
| 2 | 🟠 CONFIDENTIAL | Sensitive business info | Financial records, contracts, HR data | Encryption at rest/transit, need-to-know access |
| 3 | 🟡 INTERNAL | Internal use only | Policies, procedures, org charts | Basic access controls, no public sharing |
| 4 | 🟢 PUBLIC | Safe for public | Marketing materials, press releases | No restrictions, standard handling |

**Data Handling Requirements:**

**RESTRICTED Data:**
- Encrypted at rest (AES-256) and in transit (TLS 1.3)
- Stored only on approved, controlled systems
- Cannot be stored on portable media without encryption
- Cannot be emailed externally without explicit approval
- Annual access review required

**Data Retention Schedule:**

| Data Type | Retention Period | Disposal Method |
|:---|:---:|:---|
| Financial Records | 7 years | Secure shred + certificate |
| HR/Employee Records | 7 years after termination | Secure deletion |
| Customer PII | Duration + 3 years | NIST SP 800-88 purge |
| Security Logs | 1-3 years | Automated deletion |
| Medical Records (PHI) | 6 years (HIPAA) | NIST SP 800-88 purge |

---

### 5. 🚨 Business Continuity Plan (BCP) & Disaster Recovery

**Purpose:** Ensure continuation of critical business functions during and after disasters.

**Business Impact Analysis (BIA):**

| Critical Function | RTO | RPO | Priority |
|:---|:---:|:---:|:---:|
| Email and Communications | 1 hour | 30 minutes | P1 - Critical |
| Financial Systems | 4 hours | 1 hour | P1 - Critical |
| Customer Database | 4 hours | 1 hour | P1 - Critical |
| HR Systems | 24 hours | 4 hours | P2 - High |
| Development Environment | 72 hours | 24 hours | P3 - Medium |

**Recovery Strategies:**

**Tier 1 — Immediate (< 1 hour):**
- Cloud-based email failover (Microsoft 365 geo-redundancy)
- DNS failover to secondary site
- VPN failover to alternate gateway

**Tier 2 — Short-term (1-4 hours):**
- Database failover to hot standby replica
- Application failover to cloud infrastructure
- Alternate processing site activation

**Tier 3 — Extended (4-72 hours):**
- Full system rebuild from backup
- Vendor notification and support engagement
- Business process manual workarounds

**BCP Testing Schedule:**

| Test Type | Frequency | Last Conducted | Next Scheduled |
|:---|:---:|:---:|:---:|
| Tabletop Exercise | Quarterly | Q1 2026 | Q2 2026 |
| Functional Exercise | Semi-annual | Oct 2025 | Apr 2026 |
| Full Simulation | Annual | Dec 2025 | Dec 2026 |

---

### 6. 📱 Remote Work Security Policy

**Purpose:** Establish security requirements for remote and hybrid work arrangements.

**Requirements for Remote Workers:**

**Device Requirements:**
- Company-issued device OR personally-owned device enrolled in MDM
- Full disk encryption enabled (BitLocker/FileVault)
- Endpoint security (EDR agent) installed and active
- OS and software fully patched within 30 days of release

**Network Requirements:**
- VPN required for ALL access to internal systems
- Prohibited: Public WiFi without VPN
- Recommended: Wired connection or trusted home network
- Guest network separation: Work devices on separate SSID

**Physical Security:**
- Clean desk policy: Lock screen when leaving workstation
- No company materials visible during video calls in public
- Screen privacy filter required in public locations
- Secure home office: No unauthorized persons viewing screens

---

### 7. ⚖️ Risk Management Policy

**Framework:** ISACA COBIT + NIST SP 800-30

**Risk Appetite Statement:** [Organization] maintains a LOW risk appetite for information security risks that could impact customer data, regulatory compliance, or operational continuity.

**Risk Assessment Methodology:**

**Risk Rating Formula:**
```
Risk Score = Likelihood × Impact

Likelihood Scale:          Impact Scale:
1 = Rare (<5% chance)      1 = Negligible
2 = Unlikely (5-25%)       2 = Minor
3 = Possible (25-50%)      3 = Moderate
4 = Likely (50-75%)        4 = Major
5 = Almost Certain (>75%)  5 = Catastrophic

Risk Levels:
1-5  = LOW (Accept or monitor)
6-10 = MEDIUM (Mitigate within 90 days)
11-19 = HIGH (Mitigate within 30 days)
20-25 = CRITICAL (Mitigate immediately)
```

**Risk Treatment Options:**
- **Mitigate:** Implement controls to reduce likelihood or impact
- **Transfer:** Purchase insurance or outsource risk
- **Accept:** Document and accept residual risk (LOW only)
- **Avoid:** Discontinue the activity creating the risk

---

## 🗺️ Regulatory Compliance Mapping

<div align="center">

| Regulation | Applicability | Key Requirements | Our Controls |
|:---|:---:|:---|:---|
| HIPAA | Healthcare data | PHI protection, access controls, audit logs | AES-256, MFA, SIEM logging |
| PCI-DSS v4.0 | Payment cards | Cardholder data protection, quarterly scans | Tokenization, Nessus scans |
| GDPR | EU personal data | Consent, data subject rights, breach notification | Data inventory, DPO, 72-hr notification |
| CCPA | CA residents | Right to know, delete, opt-out | Privacy portal, data deletion workflows |
| SOC 2 Type II | Cloud services | Security, availability, confidentiality | All 5 trust service criteria |
| FISMA | Federal systems | NIST RMF, continuous monitoring | Full RMF implementation |

</div>

---

## 📊 COBIT Framework Alignment

```
COBIT 2019 Governance Objectives Implemented:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ EDM01 - Ensure Governance Framework Setting and Maintenance
✅ EDM02 - Ensure Benefits Delivery
✅ EDM03 - Ensure Risk Optimization
✅ APO12 - Managed Risk
✅ APO13 - Managed Security
✅ BAI06 - Managed IT Changes
✅ DSS02 - Managed Service Requests and Incidents
✅ DSS05 - Managed Security Services
✅ MEA01 - Managed Performance and Conformance Monitoring
```

---

## 🗂️ Repository Structure

```
GRC-Policy-Library/
├── README.md
├── policies/
│   ├── Acceptable-Use-Policy.md
│   ├── Information-Security-Policy.md
│   ├── Password-Authentication-Policy.md
│   ├── Data-Classification-Policy.md
│   ├── Remote-Work-Security-Policy.md
│   ├── Risk-Management-Policy.md
│   └── Vendor-Third-Party-Policy.md
├── plans/
│   ├── Business-Continuity-Plan.md
│   ├── Disaster-Recovery-Plan.md
│   └── Incident-Response-Plan.md
├── compliance/
│   ├── HIPAA-Controls-Mapping.md
│   ├── PCI-DSS-Controls-Mapping.md
│   ├── GDPR-Controls-Mapping.md
│   └── SOC2-Controls-Mapping.md
└── templates/
    ├── Risk-Register-Template.xlsx
    ├── BIA-Template.md
    └── Policy-Exception-Form.md
```

---

<div align="center">

**Deborah Chidimma Chukwuezi** | ISACA Trained GRC Professional
[![GitHub](https://img.shields.io/badge/Portfolio-MMA19801712-181717?style=flat-square&logo=github)](https://github.com/MMA19801712)
[![Email](https://img.shields.io/badge/Email-debchukwuezi%40gmail.com-EA4335?style=flat-square&logo=gmail)](mailto:debchukwuezi@gmail.com)

</div>
