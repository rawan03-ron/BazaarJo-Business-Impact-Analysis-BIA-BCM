# 🔄 Business Impact Analysis (`BIA`) & Continuity Report: Bazaarjo

**BCM Analyst:** Rawan Semrin  
**Organization:** BazaarJo E-Commerce Platform (Post-Outage Resilience Review)  
**Program:** NCSC — Masar Cybersecurity Training (Business Continuity Management & GRC)  
**Standards Applied:** `ISO 22301` | `NIST SP 800-34` | `PCI DSS v4.0` | `PDPL / GDPR`  
**Classification:** `TLP:WHITE` — Business Continuity & GRC Portfolio Case Study  

---

## 1. Executive Summary

Following a critical **2-hour service outage** that resulted in direct revenue loss, merchant complaints, customer refunds, and negative social media coverage, management commissioned an urgent **Business Impact Analysis (`BIA`)**. This report establishes recovery priorities across **BazaarJo's** core business processes, mapping technical, human, and third-party vendor dependencies to realistic, cost-effective **Recovery Time Objectives (`RTO`)** and **Recovery Point Objectives (`RPO`)**.

---

## 2. Completed Business Impact Analysis (`BIA`) Matrix

| Process ID | Critical Business Process | Key Dependencies (`Systems, People, Vendors`) | Financial Impact | Customer Impact | Regulatory Impact | Target `RTO` | Target `RPO` | Priority Rank |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`BP-01`** | **Payment Processing** | Payment Gateway (Vendor), Transaction DB, DevOps Team, `PCI DSS` Controls | **High (`H`)** | **High (`H`)** | **High (`H`)** | **`15 Min`** | **`1 Min`** | **Rank #1** |
| **`BP-02`** | **User Authentication & Access** | Identity Provider (`IdP`), Session Store, Security Team, `PDPL / GDPR` | **High (`H`)** | **High (`H`)** | **Medium (`M`)** | **`30 Min`** | **`5 Min`** | **Rank #2** |
| **`BP-03`** | **Order Management & Checkout** | Web Application, Inventory DB, Cloud Hosting Provider | **High (`H`)** | **High (`H`)** | **Low (`L`)** | **`1 Hr`** | **`15 Min`** | **Rank #3** |
| **`BP-04`** | **Merchant Dashboard** | API Gateway, Analytics Service, Merchant Support Team | **Medium (`M`)** | **High (`H`)** | **Low (`L`)** | **`4 Hrs`** | **`1 Hr`** | **Rank #4** |
| **`BP-05`** | **Customer Support Operations** | CRM System, Support Staff, Zendesk (Vendor) | **Low (`L`)** | **Medium (`M`)** | **Low (`L`)** | **`8 Hrs`** | **`4 Hrs`** | **Rank #5** |
| **`BP-06`** | **CI/CD Deployment Pipeline** | GitHub Enterprise, Build Runners, DevOps Engineers | **Low (`L`)** | **Low (`L`)** | **Low (`L`)** | **`24 Hrs`** | **`12 Hrs`** | **Rank #6** |
---

## 3. `RTO` & `RPO` Technical and Business Justification

### Recovery Time Objective (`RTO`) Rationale
* **Payment Processing & User Authentication (`15–30 Minutes`):** Rather than pursuing prohibitively expensive "zero-downtime" active-active architectures, a **`15-minute` RTO** for payments and **`30-minute` RTO** for authentication provides the realistic minimum window needed for automated database failover, DNS health-check propagation, and transaction integrity validation without risking split-brain data corruption.
* **CI/CD Deployment Pipeline (`24 Hours`):** Because internal code deployments do not directly interrupt live customer checkout sessions, a **`24-hour` RTO** allows incident recovery engineers to dedicate 100% of compute and human resources to restoring customer-facing revenue systems first.

### Recovery Point Objective (`RPO`) Rationale
* **Payment Processing (`1 Minute`):** Eliminates the extreme latency and cost penalties of `0-ms` synchronous cross-region writes while utilizing near-synchronous replication. A **`1-minute` RPO** guarantees negligible transaction loss that can be deterministically reconciled against payment gateway and bank settlement logs.
* **Customer Support Operations (`4 Hours`):** Minor gaps in support ticket updates during a severe infrastructure outage are operationally acceptable, as customer inquiries can be recovered from inbound email archives or re-submitted once primary checkout services stabilize.

---

## 4. Executive Flipchart: Top-3 Critical Business Processes

1. **Rank #1 — Payment Processing (`BP-01` | `RTO: 15m` / `RPO: 1m`):**
   * **Business & Regulatory Driver:** Directly governs platform revenue generation; requires continuous adherence to **`PCI DSS`** standards to preserve merchant credit card processing privileges.
2. **Rank #2 — User Authentication & Access (`BP-02` | `RTO: 30m` / `RPO: 5m`):**
   * **Business & Regulatory Driver:** Foundational gatekeeper for customer and merchant accounts; compliance with **`PDPL`** and **`GDPR`** mandates secure, auditable access controls.
3. **Rank #3 — Order Management & Checkout (`BP-03` | `RTO: 1h` / `RPO: 15m`):**
   * **Business & Regulatory Driver:** Core e-commerce fulfillment engine; prolonged unavailability drives immediate cart abandonment, customer refunds, and viral reputational damage.

---

## 5. Strategic Continuity & Resilience Recommendations

1. **Multi-AZ High-Availability Architecture:** Deploy transactional payment and inventory databases across Multi-Availability Zone (`Multi-AZ`) clusters with automated failover to consistently meet the **`1-minute` RPO** and **`15-minute` RTO**.
2. **Dedicated On-Call Escalation Roster:** Maintain a `24/7` on-call rotation comprising at least **2 Senior DevOps Engineers** and **1 Security Incident Lead** to guarantee rapid failover execution during off-hours.
3. **Quarterly Disaster Recovery (`DR`) & Compliance Drills:** Conduct quarterly tabletop and live failover simulations to validate recovery runbooks against **`PCI DSS`** and **`PDPL`** audit requirements.
