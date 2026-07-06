# AWS Cloud Security & Posture Hardening Lab

## Project Overview
This hands-on laboratory demonstrates the implementation of defensive security controls, identity governance, and operational telemetry within an Amazon Web Services (AWS) infrastructure. The project simulates real-world security engineering responsibilities, focusing on the Principle of Least Privilege (PoLP), Multi-Factor Authentication (MFA) enforcement, manual misconfiguration hunting, and forensic log analysis.

The lab is structured into three multi-activity phases to establish a robust cloud security baseline.

---

## Technical Architecture & Core Phases

### Phase 1: Identity & Access Optimization (Foundations)
*   **Root Account Hardening (Activity 3):** Enforced time-synchronized virtual Multi-Factor Authentication (MFA) across the root user account to mitigate credential stuffing and unauthorized global access risks.
*   **Identity and Access Management (IAM) Deployment (Activity 2):** Created a dedicated operational Security Operations user (`dennis-secops`) utilizing custom password policies.
*   **Principle of Least Privilege (PoLP) Implementation (Activity 2 & 3):** Established a managed IAM group (`SecurityAdminGroup`) utilizing the `PowerUserAccess` managed policy. This structure explicitly provides full operational deployment capabilities across AWS infrastructure while strictly denying the ability to modify IAM policies or alter billing structures, neutralizing lateral privilege escalation vectors. Secured this operational user with virtual MFA tokens to ensure secure authentication boundaries.

### Phase 2: Posture Assessment & Misconfiguration Hunting (Discovery)
*   **Storage Exposure Simulation (Activity 5):** Manually provisioned an Amazon S3 bucket (`dennis-security-lab-bucket-01`) with public access configurations explicitly allowed to analyze visual indicator alerts on the global resource list dashboard.
*   **Vulnerability Remediation (Activity 5):** Applied secure configuration baselines by executing an account-level and bucket-level **Block All Public Access** override, successfully mitigating data leakage vulnerabilities.
*   **Automated Posture Mapping (Activity 1):** Initialized **AWS Trusted Advisor** and **AWS Security Hub** to map deployment baselines against frameworks like the CIS AWS Foundations Benchmark, indexing active infrastructure health and exposure risks.
*   **Operational Security Monitoring & Alert Triage (Activity 4):** Evaluated generated security findings and compliance scores within the consolidated AWS Security Hub dashboard. Analyzed alert severity levels (Critical, High, Medium, Low), mapped programmatic findings to concrete architectural exposures, and prioritized remediation playbooks based on business and infrastructure impact.

### Phase 3: Threat Detection & Incident Response Baseline (Operations)
*   **Centralized Auditing Flight Recorder:** Deployed **AWS CloudTrail** (`dennis-security-audit-trail`) targeting all Management Events to capture every API call executed within the account infrastructure.
*   **Attack / Action Simulation:** Triggered explicit security events via the modifications made to S3 Public Access configurations (`PutPublicAccessBlock`).
*   **Forensic Telemetry Analysis:** Analyzed raw CloudTrail JSON log records to perform structural analysis. Inspected forensic evidence boundaries including:
    *   `userIdentity` -> `userName` to verify absolute identity attribution (`dennis-secops`).
    *   `sourceIPAddress` to trace network origins.
    *   `requestParameters` to evaluate structural state changes requested during the configuration window.

---

## Key Security Takeaways
*   **Cloud Visibility:** Cloud security monitoring operates conceptually identically to traditional on-premise logging. Standard API actions like `PutPublicAccessBlock` serve as the cloud equivalent to traditional system event IDs (e.g., Windows Event ID 4624 / Linux auditd).
*   **Fail-Safe Enforcement:** Relying on master account-level overrides (such as Global S3 Block Public Access) serves as a critical defensive layer to eliminate human error or misconfigured automated scripts.
*   **Continuous Compliance Monitoring:** Utilizing centralized dashboards like Security Hub bridges the gap between static engineering practices and continuous operational threat detection, ensuring visibility into security drift over time.
