# 🔒 NDPR, ISO 27001 & AWS Shared Responsibility — T-Secure Pay

![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)
![Compliance](https://img.shields.io/badge/Compliance-NDPR%20%7C%20ISO%2027001-green)
![Purpose](https://img.shields.io/badge/Purpose-Education%20%26%20Research-lightgrey)

---

## 📌 Author Information

| Field | Details |
|---|---|
| **Name** | Damilola Bello |
| **Email** | bdamilola181@gmail.com |
| **AltSchool ID** | ALT/SOE/025/3574 |

---

## 📑 Table of Contents

1. [Task 1: Mapping NDPR to ISO/IEC 27001:2022](#task-1-mapping-ndpr-to-isoiec-270012022)
2. [Task 2: AWS Shared Responsibility Model](#task-2-aws-shared-responsibility-model)

---

## Task 1: Mapping NDPR to ISO/IEC 27001:2022

To satisfy the Nigeria Data Protection Regulation (NDPR) during a cloud migration, mapping legal requirements to a recognized framework like **ISO/IEC 27001:2022** gives the Board a structured, auditable strategy.

Under the NDPR — specifically **Article 2.6** — data controllers must deploy adequate security measures to protect Sensitive Personal Information (SPI) against theft, cyberattacks, accidental destruction, or unauthorized access.

Below is how specific ISO 27001 (Annex A) controls directly map to and satisfy these NDPR data security requirements during T-Secure Pay's AWS hybrid migration.

### 1. Use of Cryptography

ISO 27001's technological controls recommend cryptography for data at rest and in transit. The NDPR requires that unauthorized access and data breaches be prevented during processing and transmission, stating in Article 2.6 that organizations must apply "...necessary mathematical, analytical, strategic or operational elements."

Implementing cryptography through encryption and hashing adequately complies with this NDPR requirement.

### 2. Access Control

ISO 27001 control **A.5.15** requires companies to establish and implement rules to access information and information-related assets. The NDPR requires that data is only accessible to authorized personnel on a need-to-know basis, using methods like RBAC, PoLP, and MFA.

This prevents internal data leaks and unauthorized modifications — directly addressing the NDPR requirement to protect data against unauthorized processing or accidental alteration.

### Control Mapping Summary

| Control | Maps to ISO 27001 | Maps to NDPR Requirement |
|---|---|---|
| Use of Cryptography | A.8.24 | Article 2.6 |
| Access Control | A.7.1 | Article 2.6 |

---

## Task 2: AWS Shared Responsibility Model

| # | Responsibility Area | Owned By | Justification |
|---|---|---|---|
| 1 | Physical security of the data center | **AWS** | As the infrastructure provider, AWS maintains total control over the physical facilities, perimeter security, and biometric access points housing the hardware. |
| 2 | Configuration of the guest operating system (EC2 instance) | **T-Secure Pay** | Once an EC2 instance is provisioned, T-Secure Pay has full administrative access and is solely responsible for configuring the OS firewall, user permissions, and local security settings. |
| 3 | Patching the underlying virtualization software | **AWS** | AWS manages the hypervisor and host servers that power cloud resources, ensuring the foundational virtualization layer is securely maintained without customer intervention. |
| 4 | Managing Identity and Access Management (IAM) users | **T-Secure Pay** | T-Secure Pay owns its data environment and must define who has access, what permissions they hold, and how authentication is enforced for its users. |
| 5 | Disposal of decommissioned hard drives | **AWS** | AWS handles the physical destruction and sanitization of failing or retired storage media inside their data centers according to strict industry compliance standards. |

### Summary

> **AWS** handles **Security *of* the Cloud**, while **T-Secure Pay** handles **Security *in* the Cloud**.

---

