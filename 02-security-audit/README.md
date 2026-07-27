# Project 2: Internal Security Audit & Compliance Assessment

## 📝 Executive Summary
Botium Toys is experiencing rapid international growth, raising its risk profile. This audit provides a comprehensive evaluation of the company's current security posture using the NIST CSF framework. The assessment revealed critical vulnerabilities—primarily the lack of data encryption, weak password controls, and unrestricted employee access to sensitive cardholder data. By addressing these gaps through a phased remediation plan, Botium Toys can secure its infrastructure, achieve regulatory compliance (PCI DSS, GDPR), and protect its expanding global revenue.

---

## 🏢 Business Scenario: Botium Toys
Botium Toys is a US-based small business that develops and sells toys physically and online. As their international e-commerce presence scales up—especially within the European Union (EU)—their IT department is facing immense pressure to secure infrastructure and manage data safely. Currently, the company operates with a high risk score (8/10) due to a lack of formal access controls, missing data recovery plans, and zero encryption on customer financial data, exposing them to catastrophic regulatory fines and security breaches.

- **Scope:** The entire security program at Botium Toys, including all IT-managed assets, internal processes, and compliance procedures.
- **Primary Goal:** Evaluate the current security posture, fill out the controls checklist, and provide strategic recommendations to mitigate business-impacting risks and legal fines.

---

## 📊 Controls Assessment Checklist

| Control Category | Control Name | Implemented? | Analyst Explanation and Evidence |
| :--- | :--- | :---: | :--- |
| **Administrative** | Least Privilege | ❌ No | All employees currently have access to internally stored data, including cardholder information and sensitive customer PII/SPII. |
| **Administrative** | Separation of Duties | ❌ No | Access controls related to segregation of duties are not implemented; the CEO currently runs day-to-day operations and payroll. |
| **Administrative** | Disaster Recovery Plans | ❌ No | There are currently no disaster recovery plans in place to ensure business continuity. |
| **Administrative** | Password Policies | ❌ No | Password requirements are nominal and do not align with current minimum complexity requirements (length, special characters). |
| **Technical** | Firewall |  Yes | The IT department maintains a firewall that successfully blocks traffic based on a defined set of security rules. |
| **Technical** | Intrusion Detection System (IDS) | ❌ No | The IT department has not installed an IDS to identify anomalous network traffic or potential intrusions. |
| **Technical** | Antivirus Software (AV) |  Yes | Antivirus software is fully installed and regularly monitored by the IT department. |
| **Technical** | Data Encryption | ❌ No | Encryption is completely absent, meaning customer credit card data and personal info are accepted and stored in clear text. |
| **Technical** | Data Backups | ❌ No | The IT department does not perform regular backups of critical business or customer data. |
| **Technical** | Legacy Systems Management | ❌ No | Although end-of-life systems are monitored, there is no regular schedule for these tasks and intervention procedures remain unclear. |
| **Physical** | Locks and Physical Access |  Yes | The physical location (offices, storefront, warehouse) is secured with sufficient physical locks. |
| **Physical** | CCTV System |  Yes | Up-to-date and functioning closed-circuit television (CCTV) surveillance is fully operational on-site. |
| **Physical** | Fire Detection and Prevention |  Yes | The physical facility has operational fire alarms and sprinkler systems within compliance standards. |

---

## ⚖️ Regulatory Compliance Assessment

### 💳 PCI DSS (Payment Card Industry Data Security Standard)
*Focused on secure online credit card transactions.*
- **Requirement: Authorized-only access:** `❌ Not Met` — Due to the lack of least privilege controls, all employees can view sensitive customer financial records.
- **Requirement: Secure environment & Encryption:** `❌ Not Met` — Cardholder data is transmitted and stored locally without any encryption protocols.
- **Requirement: Secure password management policies:** `❌ Not Met` — Password complexity rules are weak and there is no centralized management system.

### 🇪🇺 GDPR (General Data Protection Regulation)
*Focused on customer privacy in the European Union.*
- **Requirement: Data Privacy and Security:** `❌ Not Met` — The absence of encryption means EU customer financial and personal data is not adequately kept private or secured.
- **Requirement: 72-Hour Data Breach Notification Plan:** ` Met` — The IT department has established a formal plan to notify EU customers within 72 hours if a breach occurs.
- **Requirement: Data Classification and Inventory:** `❌ Not Met` — Current assets are listed and inventoried, but data has not been properly classified.

### 🏢 SOC (System and Organization Controls - Type 1 / Type 2)
- **Requirement: Confidentiality & Access Policies:** `❌ Not Met` — User access policies are not defined, exposing sensitive PII/SPII to unauthorized internal staff.
- **Requirement: Data Integrity & Availability:** ` Met` — The IT department has successfully integrated controls to ensure data integrity and validation.

---

## 🚨 Business & Financial Impact Analysis
- **Regulatory Penalties:** Non-compliance with GDPR for EU customers poses a high risk of severe fines from governing bodies. Additionally, failing PCI DSS compliance can lead to the revocation of credit card processing privileges, halting online sales.
- **Operational Risks:** The total absence of data backups and disaster recovery plans means a ransomware attack or database failure could lead to permanent data loss and prolonged business downtime, severely impacting revenue.

---

## 🛠️ Phased Remediation Roadmap (Prioritization)
To efficiently improve Botium Toys' security posture, the IT department should prioritize implementation into three distinct phases:

### Phase 1: High Urgency / Low Cost (Immediate)
1. **Enforce Least Privilege & Separation of Duties:** Restrict data access so only authorized payroll and finance personnel can access sensitive information.
2. **Strengthen Password Policies:** Update internal policy to enforce current complexity standards (minimum length, special characters, numbers) and implement a centralized password manager.

### Phase 2: Technical Protections (Next 30-60 Days)
1. **Implement Data Encryption:** Deploy encryption for customer financial data and PII at rest and in transit to achieve PCI DSS and GDPR compliance.
2. **Establish a Backup Strategy:** Create automated, secure backups of critical business and client data to ensure business continuity.

### Phase 3: Advanced Governance (Next 90 Days)
1. **Deploy an Intrusion Detection System (IDS):** Set up network monitoring to detect anomalous traffic and potential breaches.
2. **Formalize Legacy Systems Procedures:** Create a strict, regular schedule for maintaining, updating, and intervening in out-of-date systems.
