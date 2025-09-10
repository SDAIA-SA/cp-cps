

**Saudi National SSL Certificate Policy and Certification Practice Statement**

**Document Classification:**

**Public**

**Version Number: 2.0**

**Issue Date: July 31, 2025**

**Document Revision History**

| **Version** | **Date**   | **Author(s)**                       | **Revision Notes**                                                                                                                 |
|-------------|------------|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 2.0         | 31/07/2025 | Digital Trust Governance Department | This document replaces the Saudi National CP v1.4, the Saudi National SSL Root CA CPS v1.3, and the Saudi National SSL CA CPS v1.5 |

**Document Control**

This document shall be reviewed annually, and an update by the CA Policy Authority (PA) may occur earlier if internal or external influences affect its validity.

A digitally signed copy of this document shall be published at <https://ssl.gov.sa/repository>


# Table of Contents
- [1. Introduction](#1-introduction)
  - [1.1 Overview](#1-1-overview)
    - [1.1.1 Scope](#1-1-1-scope)
  - [1.2 Document Name and Identification](#1-2-document-name-and-identification)
  - [1.3 PKI Participants](#1-3-pki-participants)
    - [1.3.1 Certification Authority (CA)](#1-3-1-certification-authority-ca)
    - [1.3.2 Registration Authority (RA)](#1-3-2-registration-authority-ra)
    - [1.3.3 Subscribers](#1-3-3-subscribers)
    - [1.3.4 Relying Parties](#1-3-4-relying-parties)
    - [1.3.5 Other Participants](#1-3-5-other-participants)
  - [1.4 Certificate Usage](#1-4-certificate-usage)
    - [1.4.1 Appropriate Certificate Uses](#1-4-1-appropriate-certificate-uses)
    - [1.4.2 Prohibited Certificate Uses](#1-4-2-prohibited-certificate-uses)
  - [1.5 Policy Administration](#1-5-policy-administration)
    - [1.5.1 The Certificate Authority Policy Authority (CA PA)](#1-5-1-the-certificate-authority-policy-authority-ca-pa)
    - [1.5.2 Organization Administering the Document](#1-5-2-organization-administering-the-document)
    - [1.5.3 Contact Person](#1-5-3-contact-person)
    - [1.5.4 Person Determining CPS Suitability for the Policy](#1-5-4-person-determining-cps-suitability-for-the-policy)
    - [1.5.5 CP Approval Procedures](#1-5-5-cp-approval-procedures)
  - [1.6 Definitions and Acronyms](#1-6-definitions-and-acronyms)
- [2. Publication and Repository Responsibilities](#2-publication-and-repository-responsibilities)
  - [2.1 Repositories](#2-1-repositories)
  - [2.2 Publication of Certification Information](#2-2-publication-of-certification-information)
  - [2.3 Time or Frequency of Publication](#2-3-time-or-frequency-of-publication)
  - [2.4 Access Controls on Repositories](#2-4-access-controls-on-repositories)
- [3. Identification and Authentication](#3-identification-and-authentication)
  - [3.1 Naming](#3-1-naming)
    - [3.1.1 Types of Names](#3-1-1-types-of-names)
    - [3.1.2 Need for Names to be Meaningful](#3-1-2-need-for-names-to-be-meaningful)
    - [3.1.3 Anonymity or Pseudonymity of Subscribers](#3-1-3-anonymity-or-pseudonymity-of-subscribers)
    - [3.1.4 Rules for Interpreting Various Name Forms](#3-1-4-rules-for-interpreting-various-name-forms)
    - [3.1.5 Uniqueness of Names](#3-1-5-uniqueness-of-names)
    - [3.1.6 Recognition, Authentication, and Role of Trademarks](#3-1-6-recognition-authentication-and-role-of-trademarks)
  - [3.2 Initial Identity Validation](#3-2-initial-identity-validation)
    - [3.2.1 Method to Prove Possession of Private Key](#3-2-1-method-to-prove-possession-of-private-key)
    - [3.2.2 Authentication of Organization Identity](#3-2-2-authentication-of-organization-identity)
    - [3.2.3 Authentication of Individual Identity](#3-2-3-authentication-of-individual-identity)
    - [3.2.4 Non-verified Subscriber Information](#3-2-4-non-verified-subscriber-information)
    - [3.2.5 Validation of Authority](#3-2-5-validation-of-authority)
    - [3.2.6 Criteria for Interoperation](#3-2-6-criteria-for-interoperation)
    - [3.2.7 Validation of Domain Authorization or Control](#3-2-7-validation-of-domain-authorization-or-control)
    - [3.2.8 Validation of IP Address Authorization or Control](#3-2-8-validation-of-ip-address-authorization-or-control)
  - [3.3 Identification and Authentication for Re-key Requests](#3-3-identification-and-authentication-for-re-key-requests)
    - [3.3.1 Identification and Authentication for Routine Re-Key](#3-3-1-identification-and-authentication-for-routine-re-key)
    - [3.3.2 Identification and Authentication for Re-key after Revocation](#3-3-2-identification-and-authentication-for-re-key-after-revocation)
  - [3.4 Identification and Authentication for Revocation Request](#3-4-identification-and-authentication-for-revocation-request)
- [4. Certificate Life-Cycle Operational Requirements](#4-certificate-life-cycle-operational-requirements)
  - [4.1 Certificate Application](#4-1-certificate-application)
    - [4.1.1 Who Can Submit a Certificate Application](#4-1-1-who-can-submit-a-certificate-application)
    - [4.1.2 Enrolment Process and Responsibilities](#4-1-2-enrolment-process-and-responsibilities)
  - [4.2 Certificate Application Processing](#4-2-certificate-application-processing)
    - [4.2.1 Performing Identification and Authentication Functions](#4-2-1-performing-identification-and-authentication-functions)
    - [4.2.2 Approval or Rejection of Certificate Applications](#4-2-2-approval-or-rejection-of-certificate-applications)
    - [4.2.3 Time to Process Certificate Applications](#4-2-3-time-to-process-certificate-applications)
  - [4.3 Certificate Issuance](#4-3-certificate-issuance)
    - [4.3.1 CA Actions during Certificate Issuance](#4-3-1-ca-actions-during-certificate-issuance)
    - [4.3.1.1 Linting of to-be-signed Certificate content](#4-3-1-1-4311linting-of-to-be-signed-certificate-content)
    - [4.3.1.2 Linting of issued Certificates](#4-3-1-2-linting-of-issued-certificates)
    - [4.3.2 Notification to Subscriber by the CA of Issuance of Certificate](#4-3-2-notification-to-subscriber-by-the-ca-of-issuance-of-certificate)
  - [4.4 Certificate Acceptance](#4-4-certificate-acceptance)
    - [4.4.1 Conduct Constituting Certificate Acceptance](#4-4-1-conduct-constituting-certificate-acceptance)
    - [4.4.2 Publication of the Certificate by the CA](#4-4-2-publication-of-the-certificate-by-the-ca)
    - [4.4.3 Notification of Certificate Issuance by the CA to other Entities](#4-4-3-notification-of-certificate-issuance-by-the-ca-to-other-entities)
  - [4.5 Key Pair and Certificate Usage](#4-5-key-pair-and-certificate-usage)
    - [4.5.1 Subscriber Private Key and Certificate Usage](#4-5-1-subscriber-private-key-and-certificate-usage)
    - [4.5.2 Relying Party Public Key and Certificate Usage](#4-5-2-relying-party-public-key-and-certificate-usage)
  - [4.6 Certificate Renewal](#4-6-certificate-renewal)
    - [4.6.1 Circumstances for Renewal](#4-6-1-circumstances-for-renewal)
    - [4.6.2 Who May Request Renewal](#4-6-2-who-may-request-renewal)
    - [4.6.3 Processing Certificate Renewal Requests](#4-6-3-processing-certificate-renewal-requests)
    - [4.6.4 Notification of New Certificate Issuance to Subscriber](#4-6-4-notification-of-new-certificate-issuance-to-subscriber)
    - [4.6.5 Conduct Constituting Acceptance of a Renewal Certificate](#4-6-5-conduct-constituting-acceptance-of-a-renewal-certificate)
    - [4.6.6 Publication Of The Renewal Certificate by CA](#4-6-6-publication-of-the-renewal-certificate-by-ca)
    - [4.6.7 Notification of Certificate Issuance by the CA to Other Entities](#4-6-7-notification-of-certificate-issuance-by-the-ca-to-other-entities)
  - [4.7 Certificate Re-Key](#4-7-certificate-re-key)
    - [4.7.1 Circumstances for Certificate Re-key](#4-7-1-circumstances-for-certificate-re-key)
    - [4.7.2 Who May Request Certification of a New Public Key](#4-7-2-who-may-request-certification-of-a-new-public-key)
    - [4.7.3 Processing Certificate Re-keying Requests](#4-7-3-processing-certificate-re-keying-requests)
    - [4.7.4 Notification of Re-Keyed Certificate Issuance to Subscriber](#4-7-4-notification-of-re-keyed-certificate-issuance-to-subscriber)
    - [4.7.5 Conduct Constituting Acceptance of a Re-keyed Certificate](#4-7-5-conduct-constituting-acceptance-of-a-re-keyed-certificate)
    - [4.7.6 Publication of the Re-keyed Certificate by the CA](#4-7-6-publication-of-the-re-keyed-certificate-by-the-ca)
    - [4.7.7 Notification of Certificate Issuance by the CA to Other Entities](#4-7-7-notification-of-certificate-issuance-by-the-ca-to-other-entities)
  - [4.8 Certificate Modification](#4-8-certificate-modification)
    - [4.8.1 Circumstances for Certificate Modification](#4-8-1-circumstances-for-certificate-modification)
    - [4.8.2 Who May Request Certificate Modification](#4-8-2-who-may-request-certificate-modification)
    - [4.8.3 Processing Certificate Modification Requests](#4-8-3-processing-certificate-modification-requests)
    - [4.8.4 Notification of New Certificate Issuance To Subscriber](#4-8-4-notification-of-new-certificate-issuance-to-subscriber)
    - [4.8.5 Conduct Constituting Acceptance of Modified Certificate](#4-8-5-conduct-constituting-acceptance-of-modified-certificate)
    - [4.8.6 Notification of Certificate Issuance by the CA to Other Entities](#4-8-6-notification-of-certificate-issuance-by-the-ca-to-other-entities)
  - [4.9 Certificate Revocation and Suspension](#4-9-certificate-revocation-and-suspension)
    - [4.9.1 Circumstances for Revocation](#4-9-1-circumstances-for-revocation)
    - [4.9.2 Who Can Request Revocation](#4-9-2-who-can-request-revocation)
    - [4.9.3 Procedure for Revocation Request](#4-9-3-procedure-for-revocation-request)
    - [4.9.4 Revocation Request Grace Period](#4-9-4-revocation-request-grace-period)
    - [4.9.5 Time within which CA must Process the Revocation Request](#4-9-5-time-within-which-ca-must-process-the-revocation-request)
    - [4.9.6 Revocation Checking Requirement for Relying Parties](#4-9-6-revocation-checking-requirement-for-relying-parties)
    - [4.9.7 CRL Issuance Frequency](#4-9-7-crl-issuance-frequency)
    - [4.9.8 Maximum Latency of CRLs](#4-9-8-maximum-latency-of-crls)
    - [4.9.9 Online Revocation Checking/Status Availability](#4-9-9-online-revocation-checkingstatus-availability)
    - [4.9.10 Online Revocation Checking Requirements](#4-9-10-online-revocation-checking-requirements)
    - [4.9.11 Other Forms of Revocation Advertisements Available](#4-9-11-other-forms-of-revocation-advertisements-available)
    - [4.9.12 Special Requirements Related To Key Compromise](#4-9-12-special-requirements-related-to-key-compromise)
    - [4.9.13 Circumstances for Suspension](#4-9-13-circumstances-for-suspension)
    - [4.9.14 Who can Request a Suspension](#4-9-14-who-can-request-a-suspension)
    - [4.9.15 Procedure for Suspension Request](#4-9-15-procedure-for-suspension-request)
    - [4.9.16 Limits on Suspension Period](#4-9-16-limits-on-suspension-period)
  - [4.10 Certificate Status Services](#4-10-certificate-status-services)
    - [4.10.1 Operational Characteristics](#4-10-1-operational-characteristics)
    - [4.10.2 Service Availability](#4-10-2-service-availability)
    - [4.10.3 Optional Features](#4-10-3-optional-features)
  - [4.11 End of Subscription](#4-11-end-of-subscription)
  - [4.12 Key Escrow and Recovery](#4-12-key-escrow-and-recovery)
    - [4.12.1 Key Escrow and Recovery Policy and Practices](#4-12-1-key-escrow-and-recovery-policy-and-practices)
    - [4.12.2 Session key Encapsulation and Recovery Policy and Practices](#4-12-2-session-key-encapsulation-and-recovery-policy-and-practices)
- [5. Facility, Management, and Operational Controls](#5-facility-management-and-operational-controls)
  - [5.1 Physical Controls](#5-1-physical-controls)
    - [5.1.1 Site Location and Construction](#5-1-1-site-location-and-construction)
    - [5.1.2 Physical Access](#5-1-2-physical-access)
    - [5.1.3 Power and Air Conditioning](#5-1-3-power-and-air-conditioning)
    - [5.1.4 Water Exposure](#5-1-4-water-exposure)
    - [5.1.5 Fire Prevention and Protection](#5-1-5-fire-prevention-and-protection)
    - [5.1.6 Media Storage](#5-1-6-media-storage)
    - [5.1.7 Waste Disposal](#5-1-7-waste-disposal)
    - [5.1.8 Off-site Backup](#5-1-8-off-site-backup)
  - [5.2 Procedural Controls](#5-2-procedural-controls)
    - [5.2.1 Trusted Roles](#5-2-1-trusted-roles)
    - [5.2.2 Number of Persons Required per Task](#5-2-2-number-of-persons-required-per-task)
    - [5.2.3 Identification and Authentication for Each Role](#5-2-3-identification-and-authentication-for-each-role)
    - [5.2.4 Roles Requiring Separation of Duties](#5-2-4-roles-requiring-separation-of-duties)
  - [5.3 Personnel Controls](#5-3-personnel-controls)
    - [5.3.1 Qualifications, Experience, and Clearance Requirements](#5-3-1-qualifications-experience-and-clearance-requirements)
    - [5.3.2 Background Check and Clearance Procedures](#5-3-2-background-check-and-clearance-procedures)
    - [5.3.3 Training Requirements](#5-3-3-training-requirements)
    - [5.3.4 Retraining Frequency and Requirements](#5-3-4-retraining-frequency-and-requirements)
    - [5.3.5 Job Rotation Frequency and Sequence](#5-3-5-job-rotation-frequency-and-sequence)
    - [5.3.6 Sanctions for Unauthorized Actions](#5-3-6-sanctions-for-unauthorized-actions)
    - [5.3.7 Independent Contractor Requirements](#5-3-7-independent-contractor-requirements)
    - [5.3.8 Documentation Supplied to Personnel](#5-3-8-documentation-supplied-to-personnel)
  - [5.4 Audit Logging Procedures](#5-4-audit-logging-procedures)
    - [5.4.1 Types of Events Recorded](#5-4-1-types-of-events-recorded)
    - [5.4.1.1 Router and firewall activities logs](#5-4-1-1-router-and-firewall-activities-logs)
    - [5.4.2 Frequency of Processing Log](#5-4-2-frequency-of-processing-log)
    - [5.4.3 Retention Period for Audit Log](#5-4-3-retention-period-for-audit-log)
    - [5.4.4 Protection of Audit log](#5-4-4-protection-of-audit-log)
    - [5.4.5 Audit Log Backup Procedures](#5-4-5-audit-log-backup-procedures)
    - [5.4.6 Audit Collection System (Internal vs. External)](#5-4-6-audit-collection-system-internal-vs-external)
    - [5.4.7 Notification to Event-Causing Subject](#5-4-7-notification-to-event-causing-subject)
    - [5.4.8 Vulnerability Assessments](#5-4-8-vulnerability-assessments)
  - [5.5 Records Archival](#5-5-records-archival)
    - [5.5.1 Types of Events Archived](#5-5-1-types-of-events-archived)
    - [5.5.2 Retention Period for Archive](#5-5-2-retention-period-for-archive)
    - [5.5.3 Protection of Archive](#5-5-3-protection-of-archive)
    - [5.5.4 Archive Backup Procedures](#5-5-4-archive-backup-procedures)
    - [5.5.5 Requirements for Time-Stamping of Records](#5-5-5-requirements-for-time-stamping-of-records)
    - [5.5.6 Archive Collection System (Internal or External)](#5-5-6-archive-collection-system-internal-or-external)
    - [5.5.7 Procedures to Obtain and Verify Archive Information](#5-5-7-procedures-to-obtain-and-verify-archive-information)
  - [5.6 Key Changeover](#5-6-key-changeover)
  - [5.7 Compromise and Disaster Recovery](#5-7-compromise-and-disaster-recovery)
    - [5.7.1 Incident and Compromise Handling Procedures](#5-7-1-incident-and-compromise-handling-procedures)
    - [5.7.2 Computing Resources, Software, and/or Data Are Corrupted](#5-7-2-computing-resources-software-andor-data-are-corrupted)
    - [5.7.3 Recovery Procedures After Key Compromise](#5-7-3-recovery-procedures-after-key-compromise)
    - [5.7.4 Business Continuity Capabilities after a Disaster](#5-7-4-business-continuity-capabilities-after-a-disaster)
  - [5.8 CA or RA Termination](#5-8-ca-or-ra-termination)
- [6. Technical Security Controls](#6-technical-security-controls)
  - [6.1 Key Pair Generation and Installation](#6-1-key-pair-generation-and-installation)
    - [6.1.1 CA Key Pair Generation](#6-1-1-ca-key-pair-generation)
    - [6.1.2 Private Key Delivery to Subscriber](#6-1-2-private-key-delivery-to-subscriber)
    - [6.1.3 Public Key Delivery to Certificate Issuer](#6-1-3-public-key-delivery-to-certificate-issuer)
    - [6.1.4 CA Public Key Delivery to Relying Parties](#6-1-4-ca-public-key-delivery-to-relying-parties)
    - [6.1.5 Key Sizes](#6-1-5-key-sizes)
    - [6.1.6 Public Key Parameters Generation and Quality Checking](#6-1-6-public-key-parameters-generation-and-quality-checking)
    - [6.1.7 Key Usage Purposes (as per X.509 v3 key usage field)](#6-1-7-key-usage-purposes-as-per-x509-v3-key-usage-field)
  - [6.2 Private Key Protection and Cryptographic-Module Engineering Controls](#6-2-private-key-protection-and-cryptographic-module-engineering-controls)
    - [6.2.1 Cryptographic Module Standards and Controls](#6-2-1-cryptographic-module-standards-and-controls)
    - [6.2.2 Private Key Multi-Person Control](#6-2-2-private-key-multi-person-control)
    - [6.2.3 Private Key Escrow](#6-2-3-private-key-escrow)
    - [6.2.4 Private Key Backup](#6-2-4-private-key-backup)
    - [6.2.5 Private Key Archival](#6-2-5-private-key-archival)
    - [6.2.6 Private Key Transfer into or from a Cryptographic Module](#6-2-6-private-key-transfer-into-or-from-a-cryptographic-module)
    - [6.2.7 Private Key Storage on Cryptographic Module](#6-2-7-private-key-storage-on-cryptographic-module)
    - [6.2.8 Method of Activating Private Key](#6-2-8-method-of-activating-private-key)
    - [6.2.9 Method of Deactivating Private Key](#6-2-9-method-of-deactivating-private-key)
    - [6.2.10 Method of Destroying Private Key](#6-2-10-method-of-destroying-private-key)
    - [6.2.11 Cryptographic Module Rating](#6-2-11-cryptographic-module-rating)
  - [6.3 Other Aspects of Key Pair Management](#6-3-other-aspects-of-key-pair-management)
    - [6.3.1 Public Key Archival](#6-3-1-public-key-archival)
    - [6.3.2 Certificate Operational Periods and Key Pair Usage Periods](#6-3-2-certificate-operational-periods-and-key-pair-usage-periods)
  - [6.4 Activation Data](#6-4-activation-data)
    - [6.4.1 Activation Data Generation and Installation](#6-4-1-activation-data-generation-and-installation)
    - [6.4.2 Activation Data Protection](#6-4-2-activation-data-protection)
    - [6.4.3 Other Aspects of Activation Data](#6-4-3-other-aspects-of-activation-data)
  - [6.5 Computer Security Controls](#6-5-computer-security-controls)
    - [6.5.1 Specific Computer Security Technical Requirements](#6-5-1-specific-computer-security-technical-requirements)
    - [6.5.2 Computer Security Rating](#6-5-2-computer-security-rating)
  - [6.6 Life Cycle Technical Controls](#6-6-life-cycle-technical-controls)
    - [6.6.1 System Development Controls](#6-6-1-system-development-controls)
    - [6.6.2 Security Management Controls](#6-6-2-security-management-controls)
    - [6.6.3 Life Cycle Security Controls](#6-6-3-life-cycle-security-controls)
  - [6.7 Network Security Controls](#6-7-network-security-controls)
  - [6.8 Time-stamping](#6-8-time-stamping)
- [7. Certificate, CRL, and OCSP Profiles](#7-certificate-crl-and-ocsp-profiles)
  - [7.1 Certificate Profile](#7-1-certificate-profile)
    - [7.1.1 Version Numbers](#7-1-1-version-numbers)
    - [7.1.2 Certificate Extensions](#7-1-2-certificate-extensions)
    - [7.1.3 Algorithm Object Identifiers](#7-1-3-algorithm-object-identifiers)
    - [7.1.4 Name Forms](#7-1-4-name-forms)
    - [7.1.5 Name Constraints](#7-1-5-name-constraints)
    - [7.1.6 Certificate Policy Object Identifier](#7-1-6-certificate-policy-object-identifier)
    - [7.1.7 Usage of Policy Constraints Extension](#7-1-7-usage-of-policy-constraints-extension)
    - [7.1.8 Policy Qualifiers Syntax and Semantics](#7-1-8-policy-qualifiers-syntax-and-semantics)
    - [7.1.9 Processing Semantics for the Critical Certificate Policies Extension](#7-1-9-processing-semantics-for-the-critical-certificate-policies-extension)
  - [7.2 CRL Profile](#7-2-crl-profile)
    - [7.2.1 Version Numbers](#7-2-1-version-numbers)
    - [7.2.2 CRL and CRL Entry Extensions](#7-2-2-crl-and-crl-entry-extensions)
  - [7.3 OCSP Profile](#7-3-ocsp-profile)
    - [7.3.1 Version Numbers](#7-3-1-version-numbers)
    - [7.3.2 OCSP Extensions](#7-3-2-ocsp-extensions)
- [8. Compliance Audit and Other Assessments](#8-compliance-audit-and-other-assessments)
  - [8.1 Frequency or Circumstances of Assessments](#8-1-frequency-or-circumstances-of-assessments)
  - [8.2 Identity and Qualifications of Assessor](#8-2-identity-and-qualifications-of-assessor)
  - [8.3 Assessor’s Relationship to Assessed Entity](#8-3-assessors-relationship-to-assessed-entity)
  - [8.4 Topics Covered By Assessment](#8-4-topics-covered-by-assessment)
  - [8.5 Actions Taken As A Result of Deficiency](#8-5-actions-taken-as-a-result-of-deficiency)
  - [8.6 Communication of Results](#8-6-communication-of-results)
  - [8.7 Self-Audits](#8-7-self-audits)
- [9. Other Business and Legal Matters](#9-other-business-and-legal-matters)
  - [9.1 Fees](#9-1-fees)
    - [9.1.1 Certificate Issuance or Renewal Fee](#9-1-1-certificate-issuance-or-renewal-fee)
    - [9.1.2 Certificate Access Fees](#9-1-2-certificate-access-fees)
    - [9.1.3 Revocation or Status Information Access Fee](#9-1-3-revocation-or-status-information-access-fee)
    - [9.1.4 Fees for Other Services](#9-1-4-fees-for-other-services)
    - [9.1.5 Refund Policy](#9-1-5-refund-policy)
  - [9.2 Financial Responsibility](#9-2-financial-responsibility)
    - [9.2.1 Insurance Coverage](#9-2-1-insurance-coverage)
    - [9.2.2 Other Assets](#9-2-2-other-assets)
    - [9.2.3 Insurance or warranty Coverage for End-Entities](#9-2-3-insurance-or-warranty-coverage-for-end-entities)
  - [9.3 Confidentiality of Business Information](#9-3-confidentiality-of-business-information)
    - [9.3.1 Scope of Confidential Information](#9-3-1-scope-of-confidential-information)
    - [9.3.2 Information not within the Scope of Confidential Information](#9-3-2-information-not-within-the-scope-of-confidential-information)
    - [9.3.3 Responsibility to Protect Confidential Information](#9-3-3-responsibility-to-protect-confidential-information)
  - [9.4 Privacy of Personal Information](#9-4-privacy-of-personal-information)
    - [9.4.1 Privacy Plan](#9-4-1-privacy-plan)
    - [9.4.2 Information treated as Private](#9-4-2-information-treated-as-private)
    - [9.4.3 Information not deemed Private](#9-4-3-information-not-deemed-private)
    - [9.4.4 Responsibility to Protect Private Information](#9-4-4-responsibility-to-protect-private-information)
    - [9.4.5 Notice and Consent to Use Private Information](#9-4-5-notice-and-consent-to-use-private-information)
    - [9.4.6 Disclosure Pursuant to Judicial or Administrative Process](#9-4-6-disclosure-pursuant-to-judicial-or-administrative-process)
    - [9.4.7 Other Information Disclosure Circumstances](#9-4-7-other-information-disclosure-circumstances)
  - [9.5 Intellectual Property Rights](#9-5-intellectual-property-rights)
  - [9.6 Representations and Warranties](#9-6-representations-and-warranties)
    - [9.6.1 CA Representations and Warranties](#9-6-1-ca-representations-and-warranties)
    - [9.6.2 RA Representations and Warranties](#9-6-2-ra-representations-and-warranties)
    - [9.6.3 Subscriber Representations and Warranties](#9-6-3-subscriber-representations-and-warranties)
    - [9.6.4 Relying Parties Representations and Warranties](#9-6-4-relying-parties-representations-and-warranties)
    - [9.6.5 Representations and Warranties Of Other Participants](#9-6-5-representations-and-warranties-of-other-participants)
  - [9.7 Disclaimers of Warranties](#9-7-disclaimers-of-warranties)
  - [9.8 Limitations of Liability](#9-8-limitations-of-liability)
  - [9.9 Indemnities](#9-9-indemnities)
  - [9.10 Term and Termination](#9-10-term-and-termination)
    - [9.10.1 Term](#9-10-1-term)
    - [9.10.2 Termination](#9-10-2-termination)
    - [9.10.3 Effect of Termination and Survival](#9-10-3-effect-of-termination-and-survival)
  - [9.11 Individual Notices and Communications with Participants](#9-11-individual-notices-and-communications-with-participants)
  - [9.12 Amendments](#9-12-amendments)
    - [9.12.1 Procedure for Amendment](#9-12-1-procedure-for-amendment)
    - [9.12.2 Notification Mechanism and Period](#9-12-2-notification-mechanism-and-period)
    - [9.12.3 Circumstances under which OID must be Changed](#9-12-3-circumstances-under-which-oid-must-be-changed)
  - [9.13 Dispute Resolution Provisions](#9-13-dispute-resolution-provisions)
  - [9.14 Governing Law](#9-14-governing-law)
  - [9.15 Compliance with Applicable Law](#9-15-compliance-with-applicable-law)
  - [9.16 Miscellaneous Provisions](#9-16-miscellaneous-provisions)
    - [9.16.1 Entire Agreement](#9-16-1-entire-agreement)
    - [9.16.2 Assignment](#9-16-2-assignment)
    - [9.16.3 Severability](#9-16-3-severability)
    - [9.16.4 Enforcement (Attorney Fees and Waiver of Rights)](#9-16-4-enforcement-attorney-fees-and-waiver-of-rights)
    - [9.16.5 Force Majeure](#9-16-5-force-majeure)
  - [9.17 Other Provisions](#9-17-other-provisions)
- [Appendix - A: Certificate Types](#appendix---a-certificate-types)
  - [1 Saudi National SSL Root CA Certificate](#1-saudi-national-ssl-root-ca-certificate)
  - [2 Saudi National SSL (Issuing) CA Certificate](#2-saudi-national-ssl-issuing-ca-certificate)
  - [3 Saudi National SSL - OV SSL End Entity Certificate](#3-saudi-national-ssl-ov-ssl-end-entity-certificate)
  - [4 Saudi National SSL Root CA – CRL Profile](#4-saudi-national-ssl-root-ca-crl-profile)
  - [5 Saudi National SSL CA - CRL Profile](#5-saudi-national-ssl-ca-crl-profile)
  - [6 Saudi National SSL CA - Delta CRL Profile](#6-saudi-national-ssl-ca-delta-crl-profile)
  - [7 Saudi National SSL - OCSP Responder Profile](#7-saudi-national-ssl-ocsp-responder-profile)




<a id="1.-introduction"></a>
# 1. Introduction


This unified Certificate Policy and Certification Practice Statement (CP and CPS) applies to the Saudi National SSL Public Key Infrastructure (PKI), which encompasses both the Saudi National SSL Root Certification Authority (Root CA) and the Saudi National SSL Issuing Certification Authority (Issuing CA). The Kingdom of Saudi Arabia (KSA) has created a National SSL Public Key Infrastructure at Saudi Data and Artificial Intelligence Authority (SDAIA) to ensure the secure, efficient transmission and exchange of information electronically. National Information Center (NIC) is an entity under the Saudi Data and AI Authority (SDAIA) in Saudi Arabia. NIC operates the public Saudi National SSL in Saudi Arabia.

This CP and CPS defines the policies and practices by which the Saudi National SSL operates, adhering to the framework outlined in Internet Request for Comment (RFC) 3647. Sections or topics of RFC 3647 that do not apply, or where requirements are not defined, are marked as 'No stipulation'. Terms used in this document are defined in Section 1.6, Definitions and Acronyms.

The Saudi National SSL PKI conforms to the current Baseline Requirements for the Issuance and Management of Publicly-Trusted Certificates as published by the CA/Browser Forum at <https://www.cabforum.org>. In the event of any inconsistency between this document and those requirements, the Baseline Requirements take precedence.

This CP and CPS governs the issuance and management of digital certificates within the Saudi National SSL PKI. The Root CA issues certificates to subordinate CAs, while the Issuing CA issues end-entity Organization Validation (OV) SSL certificates to registered organizations within KSA, including government and commercial entities. In this document, where the term ‘Root CA’ is used, it refers to the Saudi National SSL Root CA, and where the term ‘Issuing CA’ is used, it refers to the Saudi National SSL CA.

SDAIA owns and operates the Saudi National SSL of the Kingdom of Saudi Arabia. Approved Certification Authorities (i.e., Root CA or Issuing CA) shall be issuers of digital Certificates (such as CA Certificates in the case of the Root CA and organization validation SSL Certificates in the case of the Issuing CA) to Subscribers and Relying Parties (RP) if expressly approved by the Saudi National SSL.

The term “assurance” used in this CP and CPS means how well a Relying Party can be certain of the identity binding between the Public Key and the entity whose subject name is cited in the Certificate. In addition, it also reflects how well the Relying Party can be certain that the entity whose subject name is cited in the Certificate is controlling the use of the Private Key that corresponds to the Public Key in the Certificate and how securely the system, which was used to produce the Certificate and (if appropriate) deliver the Private Key to the Subscriber.

<a id="1-1-overview"></a>
## 1.1 Overview


This unified Certificate Policy and Certification Practice Statement (CP and CPS) establishes a high assurance framework for the Saudi National SSL Public Key Infrastructure (PKI), encompassing both the Root Certification Authority (Root CA) and the Issuing Certification Authority (Issuing CA). The document defines the policies and practices governing the issuance, management, and revocation of digital certificates within the Saudi National SSL PKI. 

The CP component defines the overarching policies and assurance levels, including stringent identity verification processes conducted through the Registration Authority (RA) prior to certificate issuance. The CPS components detail the specific procedures implemented by the Root CA and Issuing CA to comply with the CP, covering the entire certificate lifecycle management process. 

The assurance level is defined as the:

-   Strength of the binding between a Public Key and the entity whose Subject name is cited in the Certificate,
-   Mechanisms used to control the use of the Private Key,
-   Security provided by the PKI itself.

Any use of or reference to this CP and CPS outside the Saudi National SSL context is completely at the using party’s risk.

As described in this CP and CPS, the Saudi National SSL has established a self-signed offline Root CA.

It is the responsibility of all parties applying for or using a digital Certificate issued under this CP and CPS to read and understand the policies and practices outlined herein. Any application for digital Certificates signifies understanding and acceptance of this CP and CPS.

This CP and CPS aims to comply with the following PKI-related standards, CA/Browser Forum and Browser/Root Programs requirements and the latest applicable versions: 

-   Browsers’ Root Program policies
-   CA/Browser Forum Baseline Requirements for the Issuance and Management of Publicly-Trusted TLS Server Certificates
-   CA/Browser Forum Network and Certificate System Security Requirements
-   WebTrust Principles and Criteria for Certification Authorities (WTCA)
-   WebTrust Principles and Criteria for Certification Authorities – TLS Baseline (WTTLS)
-   WebTrust Principles and Criteria for Certification Authorities - Network Security (WTNS)
-   National Cryptographic Standards (NCS)
-   National Security Baseline Requirements (NS BR) 

Additional supporting documents include Subscriber and Relying Party agreements, as well as the Saudi National SSL PKI Operations Policies. 

This CP and CPS governs the following Saudi National SSL CA Certificate Subject Common Names: 

1.  Saudi National SSL Root CA
2.  Saudi National SSL CA

<a id="1-1-1-scope"></a>
### 1.1.1 Scope

This unified Certificate Policy and Certification Practice Statement (CP and CPS) applies to all certificates issued within the Saudi National SSL Public Key Infrastructure (PKI). The Saudi National SSL Root Certification Authority (Root CA) issues certificates and Certificate Revocation Lists (CRLs) exclusively to approved subordinate Certification Authorities (CAs), specifically the Saudi National SSL Issuing Certification Authority (Issuing CA). The Root CA operates in a secure, offline environment to maintain the integrity of the trust anchor.

The Saudi National SSL Issuing CA, operating under the Root CA, is responsible for issuing end-entity Organization Validation (OV) SSL certificates to registered organizations within the Kingdom of Saudi Arabia (KSA), including government and commercial entities. The Issuing CA manages the lifecycle of these certificates, including issuance, renewal, and revocation, in accordance with the policies and practices outlined in this CP and CPS.

```mermaid
graph TD
    subgraph PKI["Saudi National SSL PKI"]
        A[Saudi National SSL Root CA] --> B["Saudi National SSL CA
        (Issuing CA)"]
        B --> C[End Entity Certificates]
        B --> D[End Entity Certificates]
    end
    
    classDef rootca fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    classDef issuingca fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px  
    classDef endentity fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    
    class A rootca
    class B issuingca
    class C,D endentity
    
    %%{wrap}%%

```
Figure 1 – Scope and domain of Saudi National SSL

<a id="1-2-document-name-and-identification"></a>
## 1.2 Document Name and Identification


This document serves as the unified Certificate Policy and Certification Practice Statement (CP and CPS) for the Saudi National SSL Public Key Infrastructure (PKI), encompassing both the Root Certification Authority (Root CA) and the Issuing Certification Authority (Issuing CA). It outlines the policies and practices governing the issuance, management, and revocation of digital certificates within the Saudi National SSL PKI.

The Saudi National SSL organizes its Object Identifier (OID) arcs as follows:

2.16.682.1.101.5000.1.6.1.1 Saudi National SSL CP

2.16.682.1.101.5000.1.6.1.2 Saudi National SSL Root CA CPS

2.16.682.1.101.5000.1.6.1.3 Saudi National SSL CA CPS

The base OID for the Saudi National SSL is structured as follows:

{joint-iso-itu-t(2) country(16) sa(682) sa-organizations(1) government-organizations(101) nic(5000)}

All Saudi National SSL CP and CPS documents, including this unified CP and CPS, are published in the official repository:

<https://ssl.gov.sa/repository>

Subscriber and end-entity certificates that comply with applicable community requirements, such as those set by the CA/Browser Forum, will include the following additional identifier:

-   CA/Browser Forum Baseline Requirements OID: 2.23.140.1.2.1

These identifiers ensure that the certificates issued under the Saudi National SSL PKI are recognized and trusted across various platforms and applications.

<a id="1-3-pki-participants"></a>
## 1.3 PKI Participants

The following are roles relevant to the administration and operation of the Saudi National SSL.
<a id="1-3-1-certification-authority-ca"></a>
### 1.3.1 Certification Authority (CA)


A Certification Authority (CA) shall be responsible for managing the Certificate lifecycle management tasks related to Subscriber registration, Certificate issuance, renewal, distribution, and revocation. Certificate status information is provided through a Certificate Revocation List (CRL) distribution point and/or Online Certificate Status Protocol (OCSP) responder.

The Saudi National SSL Root CA is the trust anchor for the entire Saudi National SSL. It is a self-signed CA and is operated by the Saudi National SSL. It also signs and issues Issuing CA Certificates.

The Saudi National SSL CA is chained into the trust hierarchy of the Saudi National SSL Root CA. It issues end-entity, SSL organization validation certificates and signs them.

CA tasks include, where applicable:

**The Saudi National SSL Root CA:**

-   Generation and issuance of CA Certificates,
-   Publication and distribution of CA Certificates,
-   Revocation of CA Certificates,
-   Certificate status information is provided through a Certificate Revocation List (CRL) distribution point.
-   Re-key of the Saudi National SSL CAs (i.e., Saudi National SSL Root CA and Saudi National SSL CA) signing keys,
-   Supports the establishment and maintenance of the Saudi National SSL CP and CPS,
-   Performance of all aspects of the services, operations, and infrastructure related to Certificates issued under this CP and CPS in accordance with the requirements, representations, and warranties of the Saudi National SSL CP and CPS

**The Saudi National SSL CA:**

-   Generation and issuance of SSL organization validation Certificates,
-   Publication and distribution of SSL organization validation CA Certificates,
-   Revocation of SSL organization validation Certificates,
-   Certificate status information is provided through a Certificate Revocation List (CRL) distribution point and/or Online Certificate Status Protocol (OCSP) responder.
-   Supports the establishment and maintenance of the Saudi National SSL CP and CPS,
-   Performance of all aspects of the services, operations, and infrastructure related to Certificates issued under this CP and CPS in accordance with the requirements, representations, and warranties of the Saudi National SSL CP and CPS

An Issuing CA utilizes its Issuing CA Certificate to sign and issue Certificates to end-entity Subscribers.

<a id="1-3-2-registration-authority-ra"></a>
### 1.3.2 Registration Authority (RA)


A Registration Authority is responsible for identifying and authenticating Applicants for Certificates and providing requests for revocation, re-key, re-issuance, and renewal of Certificates, where applicable. The Saudi National SSL may act as its own Registration Authority for the Certificates they issue.

An RA is obligated to perform certain functions, including the following:

-   Process Certificate application requests in accordance with the Saudi National SSL CP and CPS, and other policies and procedures concerning the Certificates issued,
-   Maintain and process all supporting documentation related to the Certificate application process,
-   Process Certificate revocation requests in accordance with this CP and CPS, and other relevant PKI Operations Policies and Procedures concerning the Certificates issued. Without limitation to the generality of the foregoing, the RA shall request the revocation of any Certificate that it has approved for issuance according to the conditions described later in section 4.9.1,
-   Comply with the provisions of the Saudi National SSL CP and CPS, including, without limitation to the generality of the foregoing, compliance with any compliance audit requirements
-   Follow the applicable agreements in accordance with the Saudi National SSL CP and CPS.

The Saudi National SSL Root CA Registration Authority responsible for:

-   Accepting, evaluating, approving, or rejecting the registration of Saudi National SSL CA Certificate applications;
-   Issuance of a Certificate in accordance with the provisions of the Saudi National SSL CA CP and CPS; and
-   Initiating the process to revoke a Saudi National SSL CA Certificate.

The Saudi National SSL CA does not use external RAs for SSL Certificates, and Registration Authority responsible for:

-   Accepting, evaluating, approving, or rejecting the registration of Certificate applications from Applicants
-   Registering Subscribers for certification services.
-   Providing systems to facilitate the identification of Subscribers;
-   Using authorized documents or sources of information to evaluate and authenticate an Applicant’s certificate application;
-   Requesting issuance of a Certificate via a multi-factor authentication process following the approval of an application and
-   Processing revocation requests
-   Maintaining and processing all supporting documentation related to the Certificate application process.

<a id="1-3-3-subscribers"></a>
### 1.3.3 Subscribers

Subscribers are the end-entity that entered into a Subscriber Agreement with the Saudi National SSL and the Subject of a Certificate. Subscribers can be natural persons on its own or applying on behalf of a legal entities. In general, the subscriber asserts that they use the private key and certificate in accordance with the Saudi National SSL CP and CPS.
Before verification and issuance of a Certificate, a Subscriber is called an Applicant.
Issuing CAs/Subordinate CAs can also be referred to as subscribers of Root CAs.
<a id="1-3-4-relying-parties"></a>
### 1.3.4 Relying Parties


A Relying Party is an entity that relies on the validity of binding the Subscriber’s Subject information to a public key in a Certificate. A Relying Party is responsible for checking the appropriate Certificate status information (revocation information) and usage parameters to determine the suitability of the Certificate for a particular use.

A Relying Party is responsible for deciding whether or how to check the Certificate's validity by checking the appropriate Certificate status information. The Relying Party can use the Certificate to verify the integrity of a digitally signed message, to identify the creator of a message, or to establish confidential communications with the holder of the Certificate. A Relying Party may use information in the Certificate (such as Certificate policy identifiers) to determine the suitability of the Certificate for a particular use.

Relying Parties use the Saudi National SSL and rely on a certificate that has been issued under the Saudi National SSL CP and CPS if:

-   The certificate has been used for the purpose for which it has been issued, as described in the Saudi National SSL CP and CPS, and applicable Subscriber Agreement;
-   The Relying Party has verified the validity of the digital certificate using procedures described in the Relying Party Agreement;
-   The Relying Party has accepted and agreed to the Relying Party Agreement at the time of relying on the certificate; it has been deemed to have done so by relying on the certificate and
-   The relying party accepts, in totality, the certificate policy applicable to the certificate, which can be identified by reference to the certificate policy OID mentioned in the certificate.

Relying Parties must always refer to the Saudi National SSL Root CA’s and the Saudi National SSL CA’s revocation information either in the form of a CRL distribution point and/or an OCSP responder.

<a id="1-3-5-other-participants"></a>
### 1.3.5 Other Participants

The Saudi National SSL and its RAs may require the services of other security, community, and application authorities. As of the drafting of this policy, no significant aspects of PKI operations are being considered for outsourcing which would meet delegated third-party status. The requirements in this policy shall be updated if should that change.  Further details of third-party requirements are included within the Third-Party Cybersecurity Policy.
<a id="1-4-certificate-usage"></a>
## 1.4 Certificate Usage

<a id="1-4-1-appropriate-certificate-uses"></a>
### 1.4.1 Appropriate Certificate Uses


Using Certificates supported by the Saudi National SSL is restricted to parties authorized by contract. Natural persons on its own or applying on behalf of a legal entities other than those authorized by contract may not use Certificates for any purpose. Certificate use is restricted by using Certificate extensions on key usage and extended key usage.

The Saudi National SSL Root CA shall issue Certificates and Certificate Revocation Lists (CRLs) only to approved CAs. The approved CAs issue Certificates (i.e., organization validation SSL Certificates) to the end entity, subscribers.

**Saudi National SSL Root CA:**

-   Serves as the trust anchor for the Saudi National SSL PKI.
-   Issues and signs certificates for subordinate CAs, specifically the Saudi National SSL CA.
-   Validates certificates issued by the Saudi National SSL CA.
-   Validates Certificate Revocation Lists (CRLs) issued by the Saudi National SSL CA.
-   Validates OCSP Responder Certificates signed by the Saudi National SSL CA.

**Saudi National SSL CA (Issuing CA):**

-   Issues end-entity Organization Validation (OV) TLS certificates as defined in the Certificate Profiles in Appendix A.
-   These certificates are typically used for server authentication and establishing secure TLS sessions.
-   The primary purpose of an SSL Certificate is to facilitate the authentication and exchange of encryption keys in order to enable the encrypted communication of information over the Internet between the Relying Party’s internet browser and a Subscriber’s secure server.
-   The assurance provided is that the Applicant has demonstrated control of the Fully Qualified Domain Name (FQDN) that is the Subject of the certificate (other information provided on the application form is not verified)

Key Usage and Extended Key Usage parameters are defined in the Certificate Profiles in Appendix A.

Subscribers should ensure that the Certificate can be used for their intended application. Unauthorized use of Certificates may result in the voiding of warranties offered by the Saudi National SSL to Subscribers and their Relying Parties.

<a id="1-4-2-prohibited-certificate-uses"></a>
### 1.4.2 Prohibited Certificate Uses


Certificate use is restricted by using Certificate extensions on key usage and extended key usage as defined in the Certificate Profiles in Appendix A.

Any usage not defined in the Certificate profiles are deemed prohibited.

Any usage of the Certificate inconsistent with these extensions is not authorized.

Certificates issued under this CP and CPS shall not be authorized for use in any circumstances or in any application which could lead to death, personal injury, or damage to property or in conjunction with on-line control equipment in hazardous environments such as in the operation of nuclear facilities, aircraft navigation or communications systems, air traffic control or direct life support machines and the Saudi National SSL shall not be liable for any claims arising from such use or where prohibited by law.

Certificates issued under this CP and CPS do not guarantee the Subject is trustworthy and operating a reputable business. Additionally, Certificates issued by the Saudi National SSL Root CA and the Saudi National SSL CA shall never be used to perform any of the following:

-   Transaction or action which may result in imprisonment if compromised or falsified
-   Transactions or actions which are deemed illegal under the laws of the Kingdom of Saudi Arabia

<a id="1-5-policy-administration"></a>
## 1.5 Policy Administration

<a id="1-5-1-the-certificate-authority-policy-authority-ca-pa"></a>
### 1.5.1 The Certificate Authority Policy Authority (CA PA)


The CA PA approves and maintains the practices, policies (i.e., CP and associated PKI Operations Policies), and procedures under which the Saudi National SSL operates. The CA PA is also responsible for governing and enforcing the policies.

The CA PA tasks shall include the following:

-   Disclosing its Business, Key Life Cycle Management, Certificate Life Cycle Management, and CA Environmental Control policies and practices in its CP and CPS. The CP and CPS are made available to appropriate parties;
-   Providing services in accordance with its disclosed practices.
-   Maintaining controls to provide reasonable assurance that its CP and CPS management process is effective, which includes:
    -   The CA PA shall have the responsibility of defining the business requirements, policies and practices for using digital Certificates and specifying them in the CP and CPS, and supporting agreements.
    -   The CA PA shall have final authority and responsibility for specifying and approving the CP and CPS.
    -   The CA PA shall approve this CP and CPS in accordance with a defined annual review process, including responsibilities for maintaining and tracking changes to the CP and CPS.
    -   Ensuring that the CP and CPS are consistent and that the CPS addresses the topics included in the CP.
    -   The CA PA shall make the CP and CPS supported by the Saudi National SSL available to Subscribers and Relying Parties.
    -   Revisions to the Saudi National SSL’s CP and CPS are made available to appropriate parties.
    -   The Saudi National SSL updates its CP and CPS to reflect changes in the environment as they occur.
  -   The Saudi National SSL provides its services in accordance with its CP and CPS;
  -   The Saudi National SSL’s operations are subject to regular review to ensure timely compliance with its CP and CPS.
-   Customizing the Subscriber Agreement and Relying Party Agreement based on the CA’s specific business requirements,
-   Making decisions on the admittance of new CAs, if applicable, and
-   Arbitration on all claims or disputes between all Saudi National SSL participants as per the Dispute Resolution Policy.

The CA PA comprises members appointed by the Saudi Data and Artificial Intelligence Authority SDAIA.

<a id="1-5-2-organization-administering-the-document"></a>
### 1.5.2 Organization Administering the Document


The Saudi National SSL CA PA, through the Digital Certification General Department, administers the CP and CPS. Request for information on the compliance of the Saudi National SSL CAs with accreditation schemes as well as any other inquiry associated with this CP and CPS, shall be addressed to:

Saudi National SSL CA PA

Email: SSLinfo@sdaia.gov.sa

Telephone: +966 11 8081013

<a id="1-5-3-contact-person"></a>
### 1.5.3 Contact Person


Queries regarding the Saudi National SSL CP and CPS shall be directed to the General Manager, Digital Certificate General Department:

Email: SSLinfo@sdaia.gov.sa

Telephone: +966 555600441

the email address used to report Certificate Problem Reports will be [support@nic.gov.sa](mailto:support@nic.gov.sa).

Any formal notices required by this CP and CPS shall be sent in accordance with the notification procedures specified in section 9.12.2 of this document.

Subscribers, Relying Parties, Application Software Suppliers, and other third parties can report suspected Private Key Compromise, Certificate misuse, or other types of fraud, compromise, misuse, inappropriate conduct, or any other matter related to Certificates by sending an email to [support@nic.gov.sa](mailto:support@nic.gov.sa).

<a id="1-5-4-person-determining-cps-suitability-for-the-policy"></a>
### 1.5.4 Person Determining CPS Suitability for the Policy

The CA PA is responsible for approving the Saudi National SSL CP and CPS, and establishing that the Saudi National SSL conforms to the requirements of this CP and CPS in accordance with the Saudi National SSL’s PKI Operations Policies and based on the results and recommendations received from a Qualified Auditor.

<a id="1-5-5-cp-approval-procedures"></a>
### 1.5.5 CP Approval Procedures

Changes or updates to the Saudi National SSL CP and CPS document must be made in accordance with the provisions contained in this CP and CPS, and are subject to review and approval by the CA PA.  Upon the CA PA's approval of a CP and CPS update, the new CP and CPS is published according to Section 2.2 Publication of Certification Information.  The updated version is binding upon all current and new Subscribers and Relying Parties and supersedes previous versions of the CP and CPS.

Meaningful changes to this CP and CPS will be shown by a new version number and date, except where the amendments are purely clerical or improvements to document quality. The CA PA has the sole authority to decide if a version number change is required.

<a id="1-6-definitions-and-acronyms"></a>
## 1.6 Definitions and Acronyms


**Affiliate:** A corporation, partnership, joint venture, or other entity controlling, controlled by, or under common control with another entity, or an agency, department, political subdivision, or any entity operating under the direct control of a Government Entity.

**Applicant:** The natural person or Legal Entity that applies for (or seeks renewal of) a Certificate. Once the Certificate is issued, the Applicant is referred to as the Subscriber. For Certificates issued to devices, the Applicant is the entity that controls or operates the device named in the Certificate, even if the device is sending the actual Certificate request.

**Applicant Representative:** A natural person or human sponsor who is either the Applicant, employed by the Applicant, or an authorized agent who has express authority to represent the Applicant:

i. who signs and submits or approves a Certificate request on behalf of the Applicant, and/or
ii. who signs and submits a Subscriber Agreement on behalf of the Applicant, and/or
iii. who acknowledges the Terms of Use on behalf of the Applicant when the Applicant is an Affiliate of the CA, or is the CA.

**Application Software Supplier:** A supplier of Internet browser software or other relying‐party application software that displays or uses Certificates and incorporates Root Certificates.

**Attestation Letter:** A letter attesting that Subject Information is correct written by an accountant, lawyer, government official, or other reliable third-party customarily relied upon for such information.

**Audit Period:** In a period‐of‐time audit, the period between the first day (start) and the last day of operations (end) is covered by the auditors in their engagement. (This is not the same as the period of time when the auditors are on‐site at the CA.) The coverage rules and maximum length of audit periods are defined in Section 8.1.

**Audit Report:** A report from a Qualified Auditor stating the Qualified Auditor’s opinion on whether an entity’s processes and controls comply with the mandatory provisions of these Requirements.

**Authorization Domain Name:** The FQDN used to obtain authorization for a given FQDN to be included in a Certificate. The CA may use the FQDN returned from a DNS CNAME lookup as the FQDN for the purposes of organization validation. If a Wildcard Domain Name is to be included in a Certificate, then the CA must remove “\*.” from the left‐most portion of the Wildcard Domain Name to yield the corresponding FQDN. The CA may prune zero or more Domain Labels of the FQDN from left to right until encountering a Base Domain Name and may use any one of the values that were yielded by pruning (including the Base Domain Name itself) for the purpose of organization validation.

**Authorized Ports:** One of the following ports: 80 (http), 443 (https), 25 (smtp), 22 (ssh).

**Automatic Certificate Management Environment (ACME) protocol:** Is a protocol that makes it possible to automate the issuance and renewal of certificates, all without human interaction.

**Base Domain Name:** The portion of an applied‐for FQDN that is the first Domain Name node left of a registry‐controlled or public suffix plus the registry‐controlled or public suffix (e.g., “example.co.uk” or “example.com”). For FQDNs where the right‐most Domain Name node is a gTLD having ICANN Specification 13 in its registry agreement, the gTLD itself may be used as the Base Domain Name.

**CAA:** From RFC 8659 (http://tools.ietf.org/html/rfc8659): “The Certification Authority Authorization (CAA) DNS Resource Record allows a DNS domain name holder to specify one or more Certification Authorities (CAs) authorized to issue Certificates for that domain name. CAA Resource Records allow a public CA to implement additional controls to reduce the risk of unintended Certificate mis‐issue.”

**CA Key Pair:** A Key Pair where the Public Key appears as the Subject Public Key Info in one or more Root CA Certificate(s) and/or Subordinate CA Certificate(s).

**Certificate:** An electronic document that uses a digital signature to bind a public key and an identity.

**Certificate Data:** Certificate requests and data related thereto (whether obtained from the Applicant or otherwise) in the CA’s possession or control or to which the CA has access.

**Certificate Management Process:** Processes, practices, and procedures associated with the use of keys, software, and hardware by which the CA verifies Certificate Data, issues Certificates, maintains a Repository, and revokes Certificates.

**Certificate Policy:** A set of rules that indicates the applicability of a named Certificate to a particular community and/or PKI implementation with common security requirements.
Certificate Problem Report: Complaint of suspected Key Compromise, Certificate misuse, or other types of fraud, compromise, misuse, or inappropriate conduct related to Certificates.

**Certificate Problem Report:** Complaint of suspected Key Compromise, Certificate misuse, or other types of fraud, compromise, misuse, or inappropriate conduct related to Certificates.

**Certificate Profile:** A set of documents or files that defines requirements for Certificate content and Certificate extensions in accordance with Section 7, e.g., a Section in a CA’s CPS or a Certificate template file used by CA software.

**Certificate Revocation List:** A regularly updated time‐stamped list of revoked Certificates created and digitally signed by the CA that issued the Certificates.

**Certification Authority:** An organization that is responsible for the creation, issuance, revocation, and management of Certificates. The term applies equally to both Root CAs and Subordinate CAs.

**Certification Practice Statement:** One of several documents forming the governance framework in which Certificates are created, issued, managed, and used.

**Control:** “Control” (and its correlative meanings, “controlled by” and “under common control with”) means the possession, directly or indirectly, of the power to (1) direct the management, personnel, finances, or plans of such entity; (2) control the election of a majority of the directors; or (3) vote that portion of voting shares required for “control” under the law of the entity’s Jurisdiction of Incorporation or Registration but in no case less than 10%.

**Country:** Either a member of the United Nations OR a geographic region recognized as a Sovereign State by at least two UN member nations.

**Cross‐Certified Subordinate CA Certificate:** A Certificate that is used to establish a trust relationship between two CAs.

**CSPRNG:** A random number generator intended for use in a cryptographic system.

**Delegated Third Party:** A natural person or Legal Entity that is not the CA but is authorized by the CA and whose activities are not within the scope of the appropriate CA audits to assist in the Certificate Management Process by performing or fulfilling one or more of the CA requirements found herein.

**DNS CAA Email Contact:** The email address defined in Appendix A.1.1 of the Baseline Requirements for the Issuance and Management of Publicly‐Trusted Certificates.

**DNS CAA Phone Contact:** The phone number defined in Appendix A.1.2 of the Baseline Requirements for the Issuance and Management of Publicly‐Trusted Certificates.

**DNS TXT Record Email Contact:** The email address defined in Appendix A.2.1 of the Baseline Requirements for the Issuance and Management of Publicly‐Trusted Certificates.

**DNS TXT Record Phone Contact:** The phone number defined in Appendix A.2.2 of the Baseline Requirements for the Issuance and Management of Publicly‐Trusted Certificates.

**Domain Contact:** The Domain Name Registrant, technical contact, or administrative contact (or the equivalent under a ccTLD) as listed in the WHOIS record of the Base Domain Name or a DNS SOA record or as obtained through direct contact with the Domain Name Registrar.

**Domain Label:** From RFC 8499 (http://tools.ietf.org/html/rfc8499): “An ordered list of zero or more octets that makes up a portion of a domain name. Using graph theory, a label identifies one node in a portion of the graph of all possible domain names.”

**Domain Name:** An ordered list of one or more Domain Labels assigned to a node in the Domain Name System.

**Domain Namespace:** The set of all possible Domain Names subordinate to a single node in the Domain Name System.

**Domain Name Registrant:** Sometimes referred to as the “owner” of a Domain Name, but more properly the person(s) or entity(ies) registered with a Domain Name Registrar as having the right to control how a Domain Name is used, such as the natural person or Legal Entity that is listed as the “Registrant” by WHOIS or the Domain Name Registrar.

**Domain Name Registrar:** A person or entity that registers Domain Names under the auspices of or by agreement with:
i. the Internet Corporation for Assigned Names and Numbers (ICANN),
ii. a national Domain Name authority/registry, or
iii. a Network Information Center (including their affiliates, contractors, delegates, successors, or assignees).

**Enterprise RA:** An employee or agent of an organization unaffiliated with the CA who authorizes the issuance of Certificates to that organization.

**Expiry Date:** The “Not After” date in a Certificate that defines the end of a Certificate’s validity period.

**Fully‐Qualified Domain Name (FQDN):** A Domain Name that includes the Domain Labels of all superior nodes in the Internet Domain Name System.

**Government Entity:** A government‐operated legal entity, agency, department, ministry, branch, or similar element of the government of a country or political subdivision within such country (such as a state, province, city, county, etc.).

**High-Risk Certificate Request:** A Request that the CA flags for additional scrutiny by reference to internal criteria and databases maintained by the CA, which may include names at higher risk for phishing or other fraudulent usage, names contained in previously rejected Certificate requests or revoked Certificates, names listed on the Miller Smiles phishing list or the Google Safe Browsing list, or names that the CA identifies using its risk‐mitigation criteria.

**Internal Name:** A string of characters (not an IP address) in a Common Name or Subject Alternative Name field of a Certificate that cannot be verified as globally unique within the public DNS at the time of Certificate issuance because it does not end with a Top Level Domain registered in IANA’s Root Zone Database.

**IP Address**: A 32‐bit or 128‐bit number assigned to a device that uses the Internet Protocol for communication.

**IP Address Contact**: The person(s) or entity(ies) registered with an IP Address Registration Authority as having the right to control how one or more IP Addresses are used.

**IP Address Registration Authority**: The Internet Assigned Numbers Authority (IANA) or a Regional Internet Registry (RIPE, APNIC, ARIN, AfriNIC, LACNIC).

**Issuing CA**: In relation to a particular Certificate, the CA that issued the Certificate. This could be either a Root CA or a Subordinate CA.

**Key Compromise**: A Private Key is said to be compromised if its value has been disclosed to an unauthorized person or an unauthorized person has had access to it.

**Key Generation Script**: A documented plan of procedures for the generation of a CA Key Pair.

**Key Pair**: The Private Key and its associated Public Key.

**LDH Label**: From RFC 5890 (http://tools.ietf.org/html/rfc5890): “A string consisting of ASCII letters, digits, and the hyphen with the further restriction that the hyphen cannot appear at the beginning or end of the string. Like all DNS labels, its total length must not exceed 63 octets.”

**Legal Entity**: An association, corporation, partnership, proprietorship, trust, government entity, or other entity with legal standing in a country’s legal system.

**Linting**: A process in which the content of digitally signed data such as a Precertificate [RFC 6962], Certificate, Certificate Revocation List, or OCSP response, or data-to-be- pg. 19 signed object such as a tbsCertificate (as described in RFC 5280, Section 4.1.1.1) is checked for conformance with the profiles and requirements defined in these Requirements.

**Non‐Reserved LDH Label**: From RFC 5890 (http://tools.ietf.org/html/rfc5890): “The set of valid LDH labels that do not have ‘--’ in the third and fourth positions.”

**Object Identifier**: A unique alphanumeric or numeric identifier registered under the International Organization for Standardization’s applicable standard for a specific object or object class.

**OCSP Responder**: An online server operated under the authority of the CA and connected to its Repository for processing Certificate status requests. See also Online Certificate Status Protocol.

**Onion Domain Name**: A Fully Qualified Domain Name ending with the RFC 7686 “.onion” Special‐Use Domain Name. For example, 2gzyxa5ihm7nsggfxnu52rck2vv4rvmdlkiu3zzui5du4xyclen53wid.onion is an Onion Domain Name, whereas torproject.org is not an Onion Domain Name.

**Online Certificate Status Protocol**: An online Certificate‐checking protocol that enables relying‐party application software to determine the status of an identified Certificate. See also OCSP Responder.

**Parent Company**: A company that Controls a Subsidiary Company.

**P‐Label**: A XN‐Label that contains the valid output of the Punycode algorithm (as defined in RFC 3492, Section 6.3) from the fifth and subsequent positions.

**Private Key**: The key of a Key Pair that is kept secret by the holder of the Key Pair and that is used to create Digital Signatures and/or to decrypt electronic records or files that were encrypted with the corresponding Public Key.

**Pending Prohibition**: The use of a behavior described with this label is highly discouraged, as it is planned to be deprecated and will likely be designated as must not in the future.

**Public Key**: The key of a Key Pair that may be publicly disclosed by the holder of the corresponding Private Key, and that is used by a Relying Party to verify Digital Signatures created with the holder’s corresponding Private Key and/or to encrypt messages so that they can be decrypted only with the holder’s corresponding Private Key.

**Public Key Infrastructure**: A set of hardware, software, people, procedures, rules, policies, and obligations used to facilitate the trustworthy creation, issuance, management, and use of Certificates and keys based on Public Key Cryptography.

**Publicly‐Trusted Certificate**: A Certificate that is trusted by virtue of the fact that its corresponding Root Certificate is distributed as a trust anchor in widely‐available application software.

**Qualified Auditor**: A natural person or Legal Entity that meets the requirements of Section 8.2.

**Random Value**: A value specified by a CA to the Applicant that exhibits at least 112 bits of entropy.

**Registered Domain Name**: A Domain Name that has been registered with a Domain Name Registrar.

**Registration Authority (RA)**: Any Legal Entity that is responsible for the identification and authentication of subjects of Certificates but is not a CA and hence does not sign or issue Certificates. An RA may assist in the Certificate application or revocation process. When “RA” is used as an adjective to describe a role or function, it does not necessarily imply a separate body but can be part of the CA.

**Reliable Data Source**: An identification document or data source used to verify Subject Identity Information that is generally recognized among commercial enterprises and governments as reliable and created by a third-party for a purpose other than the Applicant obtaining a Certificate.

**Reliable Method of Communication**: A method of communication, such as a postal/courier delivery address, telephone number, or email address verified using a source other than the Applicant Representative.

**Relying Party**: Any natural person or Legal Entity that relies on a Valid Certificate. An Application Software Supplier is not considered a Relying Party when software distributed by such a Supplier merely displays information relating to a Certificate.

**Repository**: An online database containing publicly‐disclosed PKI governance documents (such as Certificate Policies and Certification Practice Statements) and Certificate status information, either as a CRL or an OCSP response.

**Request Token**: A value derived in a method specified by the CA which binds this demonstration of control to the Certificate request. The CA should define within its CPS (or a document referenced by the CPS) the format and method of Request Tokens it accepts.

The Request Token shall incorporate the key used in the Certificate request.  
A Request Token may include a timestamp to indicate when it was created.  
A Request Token may include other information to ensure its uniqueness.  
A Request Token with a timestamp shall remain valid for 30 days from creation.  
A Request Token that includes a timestamp shall be treated as invalid if its timestamp is in the future.  
A Request Token that does not include a timestamp is valid for single use, and the CA shall not re‐use it for subsequent validation.

The binding shall use a digital signature algorithm or a cryptographic hash algorithm at least as strong as that to be used in signing the Certificate request.

**Note**: Examples of Request Tokens include, but are not limited to:  
i. a hash of the public key; or  
ii. a hash of the Subject Public Key Info [X.509]; or  
iii. a hash of a PKCS\#10 CSR.  

A Request Token may also be concatenated with a timestamp or other data. If a CA wanted to always use a hash of a PKCS\#10 CSR as a Request Token and did not want to incorporate a timestamp and did want to allow Certificate key re‐use, then the applicant might use the challenge password in the creation of a CSR with OpenSSL to ensure uniqueness even if the subject and key are identical between subsequent requests.

**Note**: This simplistic shell command produces a Request Token, which has a timestamp and a hash of a CSR. echo \`date -u +%Y%m%d%H%M\` \`sha256sum \<r2.csr\` \\\| sed "s/[ -]//g" The script outputs:
201602251811c9c863405fe7675a3988b97664ea6baf442019e4e52fa335f406f7c5f26cf14f

**Required Website Content**: A Random Value or a Request Token, together with additional information that uniquely identifies the Subscriber, as specified by the CA.

**Requirements**: The Baseline Requirements found in the Baseline Requirements for the Issuance and Management of Publicly‐Trusted Certificates.

**Reserved IP Address**: An IPv4 or IPv6 address that is contained in the address block of any entry in either of the following IANA registries:  
<https://www.iana.org/assignments/iana‐ipv4‐special‐registry/iana‐ipv4‐special‐registry.xhtml>  
<https://www.iana.org/assignments/iana‐ipv6‐special‐registry/iana‐ipv6‐special‐registry.xhtml>

**Root CA**: The top-level Certification Authority whose Root Certificate is distributed by Application Software Suppliers and issues Subordinate CA Certificates.

**Root Certificate**: The self‐signed Certificate issued by the Root CA to identify itself and to facilitate verification of Certificates issued to its Subordinate CAs.

**Sovereign State**: A state or country that administers its government and is not dependent upon, or subject to, another power.

**Subject**: The natural person, device, system, unit, or Legal Entity identified in a Certificate as the Subject. The Subject is either the Subscriber or a device under the control and operation of the Subscriber.

**Subject Identity Information**: Information that identifies the Certificate Subject. Subject Identity Information does not include a Domain Name listed in the subjectAltName extension or the Subject commonName field.

**Subordinate CA**: A Certification Authority whose Certificate is signed by the Root CA or another Subordinate CA.

**Subscriber**: A natural person or Legal Entity to whom a Certificate is issued and who is legally bound by a Subscriber Agreement or Terms of Use.

**Subscriber Agreement**: An agreement between the CA and the Applicant/Subscriber that specifies the rights and responsibilities of the parties.

**Subsidiary Company**: A company that a Parent Company controls.

**Technically Constrained Subordinate CA Certificate**: A Subordinate CA Certificate that uses a combination of Extended Key Usage and/or Name Constraint extensions, as defined within the relevant Certificate Profiles of this document, to limit the scope within which the Subordinate CA Certificate may issue Subscriber or additional Subordinate CA Certificates.

**Terms of Use**: Provisions regarding the safekeeping and acceptable uses of a Certificate issued in accordance with these Requirements when the Applicant/Subscriber is an Affiliate of the CA or is the CA.

**Test Certificate**: This term is no longer used in the Baseline Requirements.

**Trustworthy System**: Computer hardware, software, and procedures that are: reasonably secure from intrusion and misuse; provide a reasonable level of availability, reliability, and correct operation; are reasonably suited to performing their intended functions; and enforce the applicable security policy.

**Unregistered Domain Name**: A Domain Name that is not a Registered Domain Name.

**Valid Certificate**: A Certificate that passes the validation procedure specified in RFC 5280.

**Validation Specialist**: Someone who performs the information verification duties specified by these Requirements.

**Validity Period**: From RFC 5280 (http://tools.ietf.org/html/rfc5280): “The period of time from notBefore through notAfter, inclusive.”

**WHOIS**: Information retrieved directly from the Domain Name Registrar or registry operator via the protocol defined in RFC 3912, the Registry Data Access Protocol defined in RFC 7482, or an HTTPS website.

**Wildcard Certificate**: A Certificate containing at least one Wildcard Domain Name in the Subject Alternative Names in the Certificate.

**Wildcard Domain Name**: A string starting with “\*.” (U+002A ASTERISK, U+002E FULL STOP) immediately followed by a Fully‐Qualified Domain Name.

**XN‐Label**: From RFC 5890 (http://tools.ietf.org/html/rfc5890): “The class of labels that begin with the prefix "xn--" (case independent), but otherwise conform to the rules for LDH labels.”

| **Acronym** |	**Meaning** |
| --- | --- |
|AICPA | 	American Institute of Certified Public Accountants |
|ADN 	 |	Authorization Domain Name |
|CA 	 |Certification Authority |
|CAA 	 |	Certification Authority Authorization |
|ccTLD | 		Country Code Top‐Level Domain |
|CICA  |		Canadian Institute of Chartered Accountants |
|CP 	 |Certificate Policy |
|CPS 	 |	Certification Practice Statement |
|CRL 	 |	Certificate Revocation List |
|DBA 	 |	Doing Business As |
|DNS 	 |	Domain Name System |
|FIPS  |		(US Government) Federal Information Processing Standard |
|FQDN  |		Fully‐Qualified Domain Name |
|IM 	 |Instant Messaging |
|IANA  |		Internet Assigned Numbers Authority |
|ICANN | 	Internet Corporation for Assigned Names and Numbers |
|ISO 	 |	International Organization for Standardization |
|NIST  |		(US Government) National Institute of Standards and Technology |
|OCSP  |		Online Certificate Status Protocol |
|OID 	 |	Object Identifier |
|PKI 	 |	Public Key Infrastructure |
|RA 	 |Registration Authority |
|S/MIME| 	Secure MIME (Multipurpose Internet Mail Extensions) |
|SSL 	 |	Secure Sockets Layer |
|TLS 	 |	Transport Layer Security |
|VoIP  |		Voice Over Internet Protocol |
|ACME  |            Automatic Certificate Management Environment |

<a id="2-publication-and-repository-responsibilities"></a>
# 2. Publication and Repository Responsibilities

The CA shall develop, implement, enforce, and annually update this CP and CPS that describe how the CA implements the latest version of the Baseline Requirements.
<a id="2-1-repositories"></a>
## 2.1 Repositories


The Saudi National SSL shall operate repositories to support the Saudi National SSL operations. The repositories shall be directories that provide access through an appropriate standard-based access protocol.

They host the following:

-   CA Certificates:
    -   Saudi National SSL Root CA Certificate
    -   Saudi National SSL Issuing CA Certificate
-   Certificate Revocation Lists (CRLs)
-   Online Certificate Status Protocol (OCSP) responses
-   Certificate Policy (CP) and Certification Practice Statement (CPS) document
-   Subscriber and Relying Party Agreements

The Saudi National SSL does not make certain confidential information documentation, including business controls, operating procedures, security policies, processes and standards, and business continuity and recovery plans available to the public. These documents will be made available to the Qualified Auditor as required during relevant regulatory audits.

The Saudi National SSL repository is located at: <http://ssl.gov.sa/repository>.

<a id="2-2-publication-of-certification-information"></a>
## 2.2 Publication of Certification Information


The Saudi National SSL publicly discloses its CP and CPS, Subscriber Agreement, and Relying Party Agreement through its online repository. These documents are accessible 24/7 to all participants and interested parties.

The Saudi National SSL conforms to the current Baseline Requirements for the Issuance and Management of Publicly‐Trusted Certificates published at <https://www.cabforum.org>. If there is any inconsistency between this document and those Requirements, those Requirements take precedence over this document.

The Saudi National SSL publishes in the appropriate repository the Saudi National SSL CA Certificates (i.e., Saudi National SSL Root CA and Saudi National SSL CA), CRLs, and OCSP responses.

Saudi National SSL ensures revocation data for issued Certificates and its Root Certificate are available through a Repository 24 hours a day, 7 days a week.

This CP and CPS shall be available to all Saudi National SSL participants at the repository website below. This website is the only source for up-to-date documentation and reserves the right to publish newer versions without prior notice.

**CA Certificates:**

-   Saudi National SSL Root CA Certificate: <http://ssl.gov.sa/repository/certs/snsslrootca.crt>
-   Saudi National SSL CA (Issuing CA) Certificate: <http://ssl.gov.sa/repository/certs/snsslca.crt>

**Repository for CP and CPS and agreements:**

-   Saudi National SSL CP and CPS: <http://ssl.gov.sa/repository>
-   Subscriber Agreement: <http://ssl.gov.sa/repository>
-   Relying Party Agreement: <http://ssl.gov.sa/repository>

**CRLs:**

The Saudi National SSL Root CA:

<http://crl.ssl.gov.sa/snsslrootca.crl>  

The Saudi National SSL CA:

<http://crl.ssl.gov.sa/snsslca.crl>

**OCSP:**

<http://ocsp.ssl.gov.sa>

Additionally, the Saudi National SSL shall publish an approved, current, and digitally signed version of the Saudi National SSL CP and CPS, including all revisions.

The Saudi National SSL hosts test Web pages that allow Application Software Suppliers to test their software with Subscriber Certificates that are (i) valid, (ii) revoked, and (iii) expired, and that chain up to each publicly trusted Root Certificate.

The specific test URLs are as follows:

| VALID | https://good.ssl.gov.sa |
| --- | --- |
| EXPIRED | https://expired.ssl.gov.sa |
| REVOKED | https://revoked.ssl.gov.sa |


<a id="2-3-time-or-frequency-of-publication"></a>
## 2.3 Time or Frequency of Publication

The CA PA annually reviews this CP and CPS, and may make revisions and updates to policies and practices as required by changes in the Requirements, standards, laws, and regulations or other circumstances.  Any updates become binding for all Certificates that have been issued or are to be issued upon the date of the publication of the updated version of this CP and CPS.

New or modified versions of the CP and CPS, Subscriber Agreement, or Relying Party agreements are published within two weeks after being approved by the CA PA.

In order to reference that the annual review of this CP and CPS has taken place, the Saudi National SSL increments the version number and adds a dated change log entry, even if no other changes are made to the document.

The Saudi National SSL shall publish CA Certificates promptly following their generation and issuance. CRL information shall be published as set in section 4.9.7.

<a id="2-4-access-controls-on-repositories"></a>
## 2.4 Access Controls on Repositories

Certificates and Certificate status information in the repository are publicly accessible to Saudi National SSL participants and other parties on a 24X7 basis as determined by the applicable agreements and subject to routine maintenance.

The controls employed by the Saudi National SSL prevents unauthorized persons from adding, deleting, or modifying repository entries. Access restrictions are implemented on directory searches to prevent misuse and unauthorized harvesting of information.  The Saudi National SSL makes its Repository publicly available in a read‐only manner.

<a id="3-identification-and-authentication"></a>
# 3. Identification and Authentication

The Saudi National SSL maintains documented practices and procedures to authenticate the identity and/or other attributes of Applicants prior to certificate issuance. These practices are mandated and governed by the Certificate Authority Policy Authority (CA PA), which may update them as necessary to ensure alignment with applicable standards, regulations, and operational requirements.

The Saudi National SSL Root CA operates as its own Registration Authority (RA) and is responsible for verifying and authenticating the identity and other attributes of CA Applicants before including those attributes in an Issuing CA Certificate. 

Similarly, the Saudi National SSL CA functions as its own RA, authenticating and verifying the attributes of Applicants prior to their inclusion in end-entity certificates. The Saudi National SSL CA maintains verification practices and procedures for the identification and authentication of all Certificates and may update these practices at its discretion. 

These identification and authentication procedures are designed to ensure the integrity and trustworthiness of the certificates issued within the Saudi National SSL PKI.

<a id="3-1-naming"></a>
## 3.1 Naming

<a id="3-1-1-types-of-names"></a>
### 3.1.1 Types of Names


All Certificates issued under the Saudi National SSL framework utilize Distinguished Names (DNs) compliant with the X.500 standard. Each CA Certificate possesses a unique and readily identifiable DN, ensuring clarity and distinctiveness.

-   **The Saudi National SSL Root CA DN is structured as**:

    CN=Saudi National SSL Root CA, O=National Information Center, C=SA

-   **The Saudi National SSL CA (Issuing CA) DN is structured as**:

    CN=Saudi National SSL CA, O=National Information Center, C=SA

-   **End-Entity Certificates**: Subject DNs are constructed to reflect the Subscriber's identity accurately, adhering to the CA/Browser Forum Baseline Requirements. The Common Name (CN) typically represents the Fully Qualified Domain Name (FQDN) associated with the Subscriber.

The Certificate profiles for specifying names shall conform with the requirements in Section 7.

All naming conventions are approved by the Certificate Authority Policy Authority (CA PA) and detailed in the Certificate profiles outlined in Appendix A.



<a id="3-1-2-need-for-names-to-be-meaningful"></a>
### 3.1.2 Need for Names to be Meaningful

The Saudi National SSL CA Certificates issued pursuant to this CP and CPS are meaningful only if the names that appear in the Certificates are understood and used by Relying Parties. Names used in the Certificates must identify the CA in a meaningful way to which they are assigned.

The subject name in a CA Certificate must be meaningful because the Saudi National SSL provides proper evidence of the association between the name and the entity to which it belongs. The Saudi National SSL shall use distinguished names to identify the Subject of the end entity Certificates.

The Saudi National SSL Root CA DN (LDAP Notation) in the Issuer field of all Certificates and CRLs that are issued will be:

CN= Saudi National SSL Root CA, O=National Information Center, C=SA

The value of the common name attribute used is associated with the specific Saudi National SSL CA and should represent its specific purpose (e.g., SSL or Client).

The Saudi National SSL CA DN (LDAP Notation) in the Issuer field of all end-entity Certificates and CRLs that are issued will be:

CN= Saudi National SSL CA, O=National Information Center, C=SA

The value of the common name attribute used in naming Subscribers contains one of the domain names or host names related to the web server or organization, respectively.

<a id="3-1-3-anonymity-or-pseudonymity-of-subscribers"></a>
### 3.1.3 Anonymity or Pseudonymity of Subscribers

Saudi National SSL does not support issuing anonymous or pseudonymous Certificates.
<a id="3-1-4-rules-for-interpreting-various-name-forms"></a>
### 3.1.4 Rules for Interpreting Various Name Forms

Distinguished names in Certificates are interpreted using X.500 standards and ASN.1 syntax.
The Saudi National SSL only uses Uniform Resource Indicators (URIs) in accordance with the applicable Internet Engineering Task Force (IETF) standards.  Subject Alternative Name forms are interpreted in accordance with applicable ISO and IETF Standards.  The following table provides the rules for interpreting the various name forms.

| Name Form | Standard |
| --- | --- |
| DN | X.500 |
| URL | RFC-1738 |
| Internet e-mail address | RFC-822p |
| DNS | RFC-1034 |

<a id="3-1-5-uniqueness-of-names"></a>
### 3.1.5 Uniqueness of Names

All distinguished names are unique across the Saudi National SSL.  Each Saudi National SSL CA ensures that its subscribers are identifiable by a distinguished name. Each X.500 name assigned to a subscriber by a CA (i.e., in that CA's namespace) shall identify that subscriber.
The Saudi National SSL rejects a Certificate application (CA/End-entity application) in case where the name cannot sufficiently distinguish the new Certificate applicant from an existing Certificate’s Distinguished Name. The name conforms to X.500 standards for name uniqueness.
The Saudi National SSL enforces the uniqueness of each Subject name in a Certificate Authority by combining the Common Name and all the attributes of the Distinguished Name (DN) with the Certificate serial number, providing a unique electronic identity for the CA and subscriber.
<a id="3-1-6-recognition-authentication-and-role-of-trademarks"></a>
### 3.1.6 Recognition, Authentication, and Role of Trademarks

Where permitted or required, the use of a trademark is reserved to the holder of that trademark.

Applicants are prohibited from using names in their Certificates that infringe upon the intellectual property rights of others. The Saudi National SSL does not verify whether an Applicant has intellectual property rights in the name appearing in the Certificate application or arbitrate, mediate, or otherwise resolve any dispute concerning the ownership of any Domain Name, trademark, trade name, or service mark. The Saudi National SSL reserves the right, without liability to any Applicant, to reject an application because of such a dispute.

The Saudi National SSL may reject any applications or require revocation of any Certificate that is part of a dispute.

<a id="3-2-initial-identity-validation"></a>
## 3.2 Initial Identity Validation


The Saudi National SSL issues end-entity Organization Validation SSL certificates to any registered organization in KSA (including government entities).

The Saudi National SSL CAs/RAs shall validate or verify the Applicant using any legal communication or investigation necessary to identify the Legal Entity or individual, as well as the legal authorization of the requester to enter a certificate request on behalf of the Legal Entity.

The Saudi National SSL may rely on and re-use the successfully validated documents and Subject identity information, provided that the documents are still considered valid at the time of re-use.

For Issuing CA Certificates, the Saudi National SSL Root CA, acting as its own RA, the CA PA ensures that signing requests are submitted exclusively by authorized Saudi National SSL management personnel.

For end-entity certificates, the Saudi National SSL CA, also acting as its own RA, and will perform identification of the Applicant using the following means:

1.  The Applicant communicates its request for a certificate to the Saudi National SSL via email ([support@nic.gov.sa](mailto:support@nic.gov.sa)) and provides the required information in the Certificate Request Form:
    1.  Requester information
         1.  Full name
         2.  Role within the organization
         3.  Telephone number
         4.  National ID
         5.  Date of request
         6.  E-mail address
         7.  Signature
  
      Saudi National SSL CA advices requesters to secure communications through the use of encryption. If email encryption is not an option, the requester must consider encrypting the sensitive data (e.g. Certificate Request Form).  

      If the certificate requester is not legally authorized to request a certificate in the name of the organization, then additional information must be provided of a legal representative of the organization (hereby called the ‘approver’).
      
    2.  Approver information
         1.  Full name
         2.  Role within the organization
         3.  Telephone number
         4.  National ID
         5.  Date of request
         6.  E-mail address
         7.  Proof of legal authority of the organization – Either to be included in the Certificate Request Form or in the accompanying e-mail
         8.  Signature
     
    The Certificate Request Form must also hold the following details of the organization :

        1. Organization name
        2. Organization telephone number
        3. Company registration ID
        4. Organization address
        5. Organization contact e-mail
        6. Organization IP address or domain
        7. Certificate Signing Request (CSR) – Either to be included in the Certificate Request Form or in the accompanying secure e-mail
      
    An option shall be provided to the applicant whether to conduct the certificate issuance manually or automatically (using ACME method).
    If the applicant chooses the manual process, a Certificate Signing Request (CSR) shall be provided – Either to be included in the Certificate Request Form or in the accompanying secure e-mail.
    If the applicant chooses the automated method (ACME), the Certificate Signing Request (CSR) shall be submitted as part of the automation process using ACME.
  
2.  Saudi National SSL CA, CA officer (vetting operator) verifies the submitted information and evaluates the risks associated with the request.
    1.  Submitted information is validated against trusted sources that are reliable, accurate, and resistant to alteration and falsification; these sources are selected based on these criteria:
        -   The age of the information provided,
        -   The frequency of updates to the information source,
        -   The data provider and purpose of the data collection,
        -   The public accessibility of the data availability and
        -   The relative difficulty in falsifying or altering the data
    2.  In the case there are discrepancies between the information provided by the Applicant/Subscriber and the information present in the trusted source, this will lead to the rejection of the certificate request.
    3.  Validation procedures shall follow the steps outlines in coming sub-sections.
  
3.  Upon successful validation of the application information, the Applicant receives and accepts the Subscriber Agreement.
    1.  Should the application be rejected, the Saudi National SSL will notify the Applicant that the application is unsuccessful.
        1.  Where appropriate, the Saudi National SSL, at their discretion, provides the rationale for the rejection.
        2.  Where appropriate, the Applicant is responsible for starting a new application by following the application process.

4.  The Saudi National SSL will issue the Certificate to the Applicant after the Subscriber Agreement has been signed.

<a id="3-2-1-method-to-prove-possession-of-private-key"></a>
### 3.2.1 Method to Prove Possession of Private Key


The Certificate applicant must demonstrate that it rightfully holds the private key corresponding to the public key to be listed in the Certificate.

The Issuing CA must generate a Certificate Signing Request (CSR) in PKCS\#10 format, signed with its Private Key, and the Saudi National SSL Root CA validates it with the Issuing CA’s Public Key.  This requirement does not apply where the Root CA generates a key pair on behalf of the Issuing CA.

When key generation is performed under the Saudi National SSL’s direct control, proof of possession is not required.

Subscribers must prove possession of the Private Key corresponding to the Public Key registered with the Saudi National SSL CA. This can be proved by submitting a PKCS\#10 Certificate Signing Request (CSR) signed using the private key.

<a id="3-2-2-authentication-of-organization-identity"></a>
### 3.2.2 Authentication of Organization Identity


For a Certificate capable of being used for TLS-enabled servers, the Saudi National SSL must ensure that the applicant has registered all domain(s) referenced in the Certificate or has been authorized by the domain registrant to act on their behalf. This must be done using one or more methods documented in the CA/Browser Forum Baseline Requirements.

Applicants are required to indicate the organization’s name and registered or trading address. The legal existence, legal name and provided address of the organization.

The Saudi National SSL intends to issue Organization Validated certificates for registered organizations in KSA, will verify the address of operational existence of the organization and will perform a legal existence check. The Saudi National SSL will only accept provinces that are listed on official listing of provinces within the country.

Any request for organizations that are not located in KSA will follow procedures that are authorized by CA/Browsers Forum Baseline Requirements, and will have to be approved by CA PA prior to acceptance of the request.

For validating authenticity of organization identity information, the Saudi National SSL uses third-party data source that is reliable, accurate, and resistant to alteration or falsification.

These data sources have been selected according to the following criteria:

-   The age of the information provided,
-   The frequency of updates to the information source,
-   The data provider and purpose of the data collection,
-   The public accessibility of the data availability and
-   The relative difficulty in falsifying or altering the data.

The Saudi National SSL relies on official (i.e. maintained by government entities) procedures to validate the above.

The authority of the Applicant to request a Certificate on behalf of the organization must be verified in accordance with Section 3.2.5.

In the context of the Saudi National SSL Root CA, authentication of organization identity is not applicable, as the Issuing CA is an Affiliate of the Root CA. However, The CA PA verifies and validates all the information required in the Saudi National SSL CA Certificate.

<a id="3-2-3-authentication-of-individual-identity"></a>
### 3.2.3 Authentication of Individual Identity


Saudi National SSL does not include the identity of a natural person in SSL/TLS Subscriber Certificates.

<a id="3-2-4-non-verified-subscriber-information"></a>
### 3.2.4 Non-verified Subscriber Information


Saudi National SSL does not include information that has not been verified or validated in Subscriber Certificates.

<a id="3-2-5-validation-of-authority"></a>
### 3.2.5 Validation of Authority


Before issuing Certificates asserting organizational authority, the Saudi National SSL validates the subscriber’s authority to act in the name of the organization.

If the Subject Identity Information of the certificate request relates to an organization, the Saudi National SSL uses a Reliable Method of Communication to verify the authenticity and Authority of the Applicant Representative’s Certificate request.

The Saudi National SSL may use the following sources to verify the Reliable Method of Communication:

1. A government agency in the jurisdiction of the Applicant’s legal creation, existence, or recognition;
2. A third party database that is periodically updated and considered a Reliable Data Source;

Provided that the Saudi National SSL uses a Reliable Method of Communication, the Saudi National SSL may establish the authenticity of the Certificate request directly with the Applicant Representative or with an authoritative source within the Applicant’s organization.

The Saudi National SSL shall establish a process that allows an Applicant to specify the individuals who may request Certificates for a given Organization. If an Applicant specifies, in writing, the individuals who may request a Certificate, then the Saudi National SSL shall not accept any Certificate requests outside this specification for the given Organization. The Saudi National SSL shall provide an Applicant with a list of its authorized Certificate requesters upon the Applicant’s verified written request.

For the Saudi National Root CA, the CA PA validates that requests related to the Saudi National SSL CA Certificates, such as initial registration, or revocation, are only submitted by authorized Saudi National SSL management personnel.

<a id="3-2-6-criteria-for-interoperation"></a>
### 3.2.6 Criteria for Interoperation


No stipulation.

<a id="3-2-7-validation-of-domain-authorization-or-control"></a>
### 3.2.7 Validation of Domain Authorization or Control


The methods listed below for validating the authorization or control over the domain will be specified by the Applicant in the Certificate Request Form or throughout the application process.

Prior to issuance, the Saudi National SSL will validate each Fully‐Qualified Domain Name (FQDN) listed in the Certificate Request Form according to the following approved methods by the CA/Browser Forum:

-   DNS Change (section 3.2.2.4.7 of the SSL Baseline Requirements SSL BR)
-   Agreed-Upon Change to Website (section 3.2.2.4.18 of the SSL BR)
-   Wildcard domain validation (section 3.2.2.6 of the SSL BR)
-   Agreed Upon Change to Website - ACME (section 3.2.2.4.19 of the SSL Baseline Requirements SSL BR)

The Saudi National SSL does not issue Certificates that include FQDNs that are Onion Domain Names.

The Saudi National SSL will only accept DNS Change validation method for Wildcard Domain validation.

Most of the approved methods used by Saudi National SSL will rely on the use of a Random Value (Request Token) that must be unique to the certificate request. Additionally, the Random Value will remain valid for no more than 30 days from its creation. An expiry check must be performed and validated by the CA officer handling the request.

The Random Value must have at least 112 bits of entropy and is created by Saudi National SSL itself.

When one of the approved methods have been successfully executed, the Saudi National SSL will initiate the Subscriber Agreement signature process with the Applicant.

High risk certificate request is a request that Saudi National SSL flags for additional scrutiny by reference to internal criteria and databases maintained by Saudi National SSL.

Saudi National SSL validates each FQDN against the domain’s CAA records. Saudi National SSL’s CAA issuer domain is “ssl.gov.sa”. If a CAA record exists that does not list ssl.gov.sa as an authorized CA, then the certificate is not issued. As per RFC 8659, if the CAA records do not restrict issuance to any CA, then the certificate may be issued.

Validation of Domain Authorization or Control is not applicable for the Saudi National SSL Root CA.

<a id="3-2-8-validation-of-ip-address-authorization-or-control"></a>
### 3.2.8 Validation of IP Address Authorization or Control


The methods listed below for validating the authorization or control over the domain will be specified by the Applicant in the Certificate Request Form or throughout the application process.

Prior to issuance, the Saudi National SSL will validate each IP Address listed in the Certificate Request Form according to the following approved methods by the CA/Browser Forum:

-   Agreed-Upon Change to Website (section 3.2.2.5.1 of the SSL BR)
-   Reverse Address Lookup (section 3.2.2.5.3 of the SSL BR)
-   ACME “http 01” method for IP Addresses (section 3.2.2.5.6 of the SSL Baseline Requirements SSL BR)

When the methods specified above require the use of a Random Value, then the same requirements as stated in the section above are applicable.

The Saudi National SSL shall not issue Certificates containing Internal Names or Reserved IP Addresses.

<a id="3-3-identification-and-authentication-for-re-key-requests"></a>
## 3.3 Identification and Authentication for Re-key Requests


Not applicable. The Saudi National SSL will treat any re-key request as new certificate request.

<a id="3-3-1-identification-and-authentication-for-routine-re-key"></a>
### 3.3.1 Identification and Authentication for Routine Re-Key


Not applicable. The Saudi National SSL will treat any re-key request as new certificate request.

<a id="3-3-2-identification-and-authentication-for-re-key-after-revocation"></a>
### 3.3.2 Identification and Authentication for Re-key after Revocation


Not applicable. The Saudi National SSL will treat any re-key request as new certificate request.

<a id="3-4-identification-and-authentication-for-revocation-request"></a>
## 3.4 Identification and Authentication for Revocation Request


Prior to the revocation of a Certificate, the Saudi National SSL CA verifies that the revocation has been requested by an entity authorized to request revocation and that the reason for revocation is valid. The Saudi National SSL accepts revocation requests from:

1.  The Subscriber requested via email using the Certificate Revocation Form, available on the Saudi National SSL public repository.
2.  The Saudi National SSL Certificate Authorities Department team, upon approval from the CA Administrator

Revocation requests from the Subscriber can be sent to [support@nic.gov.sa](mailto:support@nic.gov.sa), which is monitored 24/7. Saudi National SSL CA advices requesters to secure communications through the use of encryption. If email encryption is not an option, the requester must consider encrypting the sensitive data (e.g. Certificate Revocation Form ).

The requester must provide the following information below:

-   Certificate Serial Number
-   Reason for revocation including, but not limited to, the following:
    -   Cessation of operation
    -   Private key compromise
    -   Original certificate request was not authorized
    -   Information in the certificate has changed
    -   Use of weak keys
    -   Other (Any other reason requiring a certificate revocation)
-   Revocation Requestor Information such as:
    -   Full name (first and last)
    -   Telephone Number
    -   Date of request
    -   E-mail
    -   Signature

Revocation requests are processed only after proper authentication by the Saudi National SSL.

Revocation requested by entities that are not the subscriber are considered Certificate Problem Report (see section 4.9.2).

In the context of The Saudi National SSL Root CA, the Saudi National SSL authenticates all revocation requests. The revocation of a Saudi National SSL CA Certificate is approved by the CA PA via email.

<a id="4-certificate-life-cycle-operational-requirements"></a>
# 4. Certificate Life-Cycle Operational Requirements


<a id="4-1-certificate-application"></a>
## 4.1 Certificate Application


This section specifies the requirements for an initial application for Certificate issuance by Saudi National SSL.

The Certificate application process must provide sufficient information (as per Section 3.2) to:

-   Generate a secure and cryptographically sound Key Pair
-   Obtain the applicant’s public key and verify the applicant’s possession of the private key for each certificate required
-   Agree to the terms and conditions of the Saudi National SSL CP and CPS, and the Subscriber Agreement and
-   Complete and submit a Certificate Application, providing all information requested by an RA without any errors, misrepresentation or omissions.

These steps may be performed in any order that is convenient for the Saudi National SSL and applicants that does not compromise security, but all must be completed before Certificate issuance.

All communications pertaining to Root CA activities occur via forms, emails or in the context of a Key Ceremony.

<a id="4-1-1-who-can-submit-a-certificate-application"></a>
### 4.1.1 Who Can Submit a Certificate Application


Issuing CA Certificates:

-   For a CA Certificate application, a key generation script must be prepared with all of the relevant certificate application details including the CSR and a finalized copy emailed to the CA PA for review and approval. Once the CA PA approves the CA certificate application request via the key ceremony script, a key ceremony will be held to generate the CA certificate.
-   The Saudi National SSL Root CA does not issue individual or device-end entity Certificates.
-   The General Manager from the CA PA will submit the request to create a new Issuing CA in writing via email.

End-Entity Certificates:

-   The Subscriber or RA acting on behalf of the Subscriber may submit a Certificate application to the Saudi National SSL, under the condition the request is appropriately authorized and not included in any blacklist.
-   The Saudi National SSL develops, maintains, and implements documented procedures that identify and require additional verification activity for High Risk Certificate Requests prior to the Certificate’s approval, as reasonably necessary to ensure that such requests are properly verified under these Requirements.
-   The Saudi National SSL maintains a blacklist of individuals or entities from which it will not accept Certificate applications. The blacklist includes all previously revoked Certificates for key compromise. Criteria for adding a Subscriber/Applicant to a Blacklist is at the sole discretion of the management of the Saudi National SSL.

The Saudi National SSL might reject Certificate requests due to suspected phishing or other fraudulent usage or concerns.

<a id="4-1-2-enrolment-process-and-responsibilities"></a>
### 4.1.2 Enrolment Process and Responsibilities


Issuing CA Certificates:

The application process of Issuing CA Certificates requires the following steps:

-   Digital Certification General Manager will complete an email request or an application for a Saudi National SSL CA Certificate and submits it to the CA PA.
-   The CA PA verifies and validates all the information required in the Saudi National SSL CA Certificate.
-   The CA PA approves or rejects the request for a Saudi National SSL CA Certificate.

The enrolment process of Issuing CA Certificates includes the following steps:

-   The CA PA schedules a key ceremony with the Certificate Authorities Department with a key script at a secure location where the appropriate physical and logical safeguards have been implemented based on WebTrust standards to establish the Saudi National SSL CA
-   Conduct key generation for the new Saudi National SSL CA in the Saudi National SSL CA HSM
-   During the key ceremony, submit a CSR from the Saudi National SSL CA to the Saudi National SSL Root CA;
-   The Saudi National SSL Root CA will validate and sign the Saudi National SSL CA CSR and issue the Saudi National SSL CA Certificate;
-   Install the Saudi National SSL CA Certificate on the Saudi National SSL CA system.
-   Clone new keys and the Saudi National CA Certificate to backup HSM(s).

End-Entity Certificates:

For OV SSL/TLS certificates, an Applicant may submit a Certificate Application to the Saudi National SSL CA via email to [support@nic.gov.sa](mailto:support@nic.gov.sa). This is the mechanism through which an Application/Subscriber/Authorized representative submits new Certificate requests and revocation requests.

Applicants should submit sufficient information to allow the Saudi National SSL CA to perform the required verification as per Section 3.2 of this CP and CPS successfully. The Saudi National SSL protects communications and securely stored information presented by the Applicant during the application process.

As part of verification by the Saudi National SSL, the enrolment process includes the following steps:

-   Submission of Subscriber Request Form through encrypted mail from the Subscriber to the Saudi National SSL CA; the CSR shall be submitted as part of the Subscriber Request Form where the manual process is chosen. If the automation method is chosen, the CSR shall be submitted through ACME.
-   Signing the Subscriber Agreement;
-   The Saudi National SSL CA validates and signs the Subscriber CSR and certificate data submitted and
-   Issues the Subscriber Certificate

<a id="4-2-certificate-application-processing"></a>
## 4.2 Certificate Application Processing


<a id="4-2-1-performing-identification-and-authentication-functions"></a>
### 4.2.1 Performing Identification and Authentication Functions


Issuing CA Certificates:
For the issuance of CA certificates, the CA PA validates that signing requests for Issuing CA Certificates are only submitted by the authorized Saudi National SSL PKI management personnel. Identification and Authentication functions are performed in accordance with a Key Ceremony Script. In general, participants are identified and authenticated by a CA Audit Administrator and an External Auditor (when present) during the CA Certificate issuance Key Ceremony.

End-Entity Certificates:
Application information must include, but not be limited to, at least one FQDN to be included in the Certificate.  Any other information to be included in the Certificate is supported with additional evidence to enable the Saudi National SSL validate specialists to verify the information as set forth in Section 3.2.  The Saudi National SSL performs domain/IP addresses verification for SSL/TLS certificates.
All communications are securely stored along with all information presented directly by the Applicant during the application process.
Once verification processes are completed, the Saudi National SSL retains all relevant information received in conformance with the requirements of the Subscriber Agreement, and the Saudi National SSL CP and CPS.
The Saudi National SSL may use the documents and data provided in Section 3.2 to verify certificate information and may reuse previous validations themselves, provided that the data or document was obtained no more than 825 days prior to issuing the Certificate. For validation of Domain Names and IP Addresses, any data, document, or completed validation used must be obtained no more than 398 days prior to issuing the Certificate.

The Saudi National SSL develops, maintains, and implements documented procedures that identify and require additional verification activity for High Risk Certificate Requests prior to the Certificate’s approval, as reasonably necessary to ensure that such requests are properly verified under these Requirements. If any request is marked as High Risk, further validation and approval are performed by the CA Officer Team Lead.

<a id="4-2-2-approval-or-rejection-of-certificate-applications"></a>
### 4.2.2 Approval or Rejection of Certificate Applications


Issuing CA Certificates:

The CA PA may approve the request for an SSL Issuing CA Certificate, assuming all verification of Certificate information can be completed successfully. The CA PA may reject applications for the following reasons:

-   The CA PA cannot successfully verify or validate the information to be published on the Saudi National SSL CA Certificate.
-   The CA PA may reject requests if there is a potential for negative consequences to the Saudi National SSL’s brand, reputation, or operations in accepting the request.

The CA PA is not obligated to provide a reason for rejecting a Certificate Request.

End-Entity Certificates:

The Saudi National SSL CA Officer approves an application for a Subscriber Certificate if the following criteria are met;

-   Successful identification and authentication of all required Subscriber information as described in the Subscriber Agreement and outlined in Section 3.2 of this CP and CPS.

The Saudi National SSL CA Officer may reject a certificate application for a valid business reason.

These reasons may include, but are not limited to:

-   Identification and authentication of all required Subscriber information as described in the Subscriber Agreement and this CP and CPS cannot be completed;
-   Applicants who have previously been rejected or have previously violated a provision of their Subscriber Agreement or are listed on the internal blacklist or deemed High Risk.
-   The Subscriber fails to furnish supporting documentation upon request;
-   The Subscriber fails to respond to notices within a specified time.

A certificate application may be rejected for any other reason deemed appropriate by the CA Officer. The Saudi National SSL is not obligated to provide a reason for rejection to an Applicant.

<a id="4-2-3-time-to-process-certificate-applications"></a>
### 4.2.3 Time to Process Certificate Applications


The time to process certificate applications is defined as two weeks, in accordance with the work calendar defined for the Kingdom of Saudi Arabia.
The Saudi National SSL shall not be responsible for processing delays initiated by the Applicant or from events outside the Saudi National SSL’s control. If certificate application delays are caused by issues that are outside of the control of the Saudi National SSL, the Saudi National SSL will attempt to keep the Applicant informed of expected delays.

<a id="4-3-certificate-issuance"></a>
## 4.3 Certificate Issuance


<a id="4-3-1-ca-actions-during-certificate-issuance"></a>
### 4.3.1 CA Actions during Certificate Issuance


Issuing CA Certificates:
The Saudi SSL Root CA only accepts Certificate issuance requests for SSL Issuing CAs approved by the CA PA. The CA PA satisfies that the information provided by the SSL Issuing CA is accurate and that the verification checks have been completed.
After approval by the CA PA, the Digital Certification General Manager or authorized delegate arranges for the creation and operation of the new Issuing CA and submits a CSR from the SSL Issuing CA to the Saudi National SSL Root CA. The Saudi National SSL Root CA may then generate and digitally sign the Issuing CA Certificate that was applied for. The details of the CA application request along with the CA CSR are included in the key ceremony script.
The procedure for the Saudi National SSL Root CA to perform a Certificate signing operation requires the presence of two trusted roles to perform the procedure using a key generation script via a Key Ceremony.

End-Entity Certificates:
The Saudi National SSL CA accepts Certificate requests directly through the RAs. RAs directly operated by the Saudi National SSL CA shall ensure that all information sent to the Saudi National SSL is verified and authenticated securely.
Upon completing necessary validation checks, as outlined in Section 3.2 of this CP and CPS, the Saudi National SSL CA will send the Subscriber Agreement to the Applicant for Signature. Upon receipt of a signed signature, the end-entity Certificate will be created and issued.
End-entity certificates are automatically delivered to the Subscriber via email. Should the certificate be rejected by the Subscriber, the CA Officer will begin an investigation with the Subscriber.

<a id="4-3-1-1-4311linting-of-to-be-signed-certificate-content"></a>
### 4.3.1.1 Linting of to-be-signed Certificate content


Due to the complexity involved in implementing Certificate Profiles that conform to the CAB Forum Baseline Requirements, the Saudi National SSL CA implements a Linting process to test the technical conformity of each to-be-signed artifact prior to signing it. A Certificate Transparency pre-certificate is used where the validator is run on the tbsCertificate (Certificate Transparency pre-certificate, RFC6962) before the final certificate is signed and prior to the CT pre-certificate being submitted to any CT logs. A Pre-sign certificate is also used where the validator is run on a certificate signed with a hardcoded dummy key, before any CT pre-certificate or final certificate has been produced.

The Saudi National SSL CA uses the Linting tools that have been widely adopted by the industry (see <https://cabforum.org/resources/tools/>).


<a id="4312-linting-of-issued-certificates"></a>
### 4.3.1.2 Linting of issued Certificates


The Saudi National SSL CA may use a Linting process to test each issued Certificate.

<a id="4-3-2-notification-to-subscriber-by-the-ca-of-issuance-of-certificate"></a>
### 4.3.2 Notification to Subscriber by the CA of Issuance of Certificate


For CA certificates, The Digital Certification General Manager provides written confirmation via email to the CA PA of the issuance of the Issuing CA Certificate.
End Entity Subscriber Certificates are issued via email.  The Saudi National SSL notifies the Subscriber of the issuance of a Certificate at an email address that the Subscriber supplied during the enrolment process.

<a id="4-4-certificate-acceptance"></a>
## 4.4 Certificate Acceptance

<a id="4-4-1-conduct-constituting-certificate-acceptance"></a>
### 4.4.1 Conduct Constituting Certificate Acceptance


For CA certificates, after issuance of the Saudi National SSL CA Certificate, the Certificate Authorities Department checks that the Certificate content is accurate based on the details included in the key generation script. If there are any inaccuracies, then the Certificate is revoked. Acceptance of the Certificate is signified by the approval and/or sign off of the key generation script by the CA PA or authorized delegate.

For end entity subscriber Certificates, once the subscriber receives the end entity Certificate via email, the Saudi National SSL will instruct subscribers to review details of the Certificate and advise of any issues with the details in the certificate to be corrected. If there are no issues with the certificate within 7 days of receipt by the subscriber, the use of an end entity or subscriber Certificate or the reliance upon an end entity or subscriber Certificate signifies acceptance by the Saudi National SSL of the terms and conditions of the Saudi National SSL CP and CPS by which they irrevocably agree to be bound.


<a id="4-4-2-publication-of-the-certificate-by-the-ca"></a>
### 4.4.2 Publication of the Certificate by the CA


Saudi National SSL CAs may deliver or publish a Certificate as follows:

1. CA Certificates: Once the Saudi National SSL Root CA accepts and generates the Saudi National SSL Certificate, it publishes it in the repository at <http://ssl.gov.sa/repository>.

2. Subscriber Certificates: by making the Certificate available to the Subscriber via email or an authorized person acting on behalf of the subscriber. Saudi National SSL publishes a certificate by delivering it to the Subscriber and may also publish to one or more Certificate Transparency Logs.

<a id="4-4-3-notification-of-certificate-issuance-by-the-ca-to-other-entities"></a>
### 4.4.3 Notification of Certificate Issuance by the CA to other Entities


No stipulation.

<a id="4-5-key-pair-and-certificate-usage"></a>
## 4.5 Key Pair and Certificate Usage


<a id="4-5-1-subscriber-private-key-and-certificate-usage"></a>
### 4.5.1 Subscriber Private Key and Certificate Usage


Subscribers and the Saudi National SSL shall use their Certificates exclusively for legal and authorized purposes in accordance with the terms and conditions of the Subscriber Agreement, this CP and CPS, and applicable laws. A Subscriber shall secure the private key and take reasonable and necessary precautions to prevent loss, disclosure, modification, or unauthorized use. This includes password, or other activation data that is used to control access to the Subscriber’s private key. The Saudi National SSL Subscriber Agreement identifies the obligations of the Subscriber with respect to Private Key protection.

Subscribers and the Saudi National SSL must use their private keys and Certificates in strict compliance with this CP and CPS. Private Keys must only be used as specified in the appropriate key usage and extended key usage fields as indicated in the corresponding Certificate, see Appendix A of this CP and CPS.

The Saudi National SSL shall protect their CA Private Keys from access by any other party and notify the CA PA upon the compromise of the private key or any reasonable suspicion of compromise.

<a id="4-5-2-relying-party-public-key-and-certificate-usage"></a>
### 4.5.2 Relying Party Public Key and Certificate Usage


Relying parties shall use public key Certificates and associated public keys as constrained by the Certificates' extensions (such as key usage, extended key usage, Certificate policies, etc.). The Relying Party is solely responsible for deciding whether or not to rely on the information in a Certificate provided to accept or reject their participation in the transaction.

Relying Parties must verify that the Certificate is valid by examining the CRL or OCSP Responders provided by the Saudi National SSL before initiating a transaction involving such Certificate.

The Saudi National SSL provides a Relying Party agreement, the contents of which are presented to the Relying Party via the Saudi National SSL Repository at <http://ssl.gov.sa/repository> . Relying Parties should perform a risk assessment to ensure that their reliance on a Certificate is appropriate. Relying Parties must assess:

1.  The appropriateness of the use of a Certificate for any given purpose and that it is not prohibited or otherwise restricted by this CP and CPS.
2.  That the Certificate is being used in accordance with the basic constraints, key usage, and extended key usage extensions included in the certificate.
3.  The revocation status of the certificate and all the CAs in the chain that issued the certificate.

Software used by Relying Parties should be fully compliant with X.509 standards.

<a id="4-6-certificate-renewal"></a>
## 4.6 Certificate Renewal


<a id="4-6-1-circumstances-for-renewal"></a>
### 4.6.1 Circumstances for Renewal


Certificate renewal is issuing a new Certificate without changing the public key or other information and extending the validity period. The Saudi National SSL does not support the renewal of CA Certificates or end entity subscriber Certificates, therefore no stipulation.  Certificate renewals are treated like a new certificate request.

<a id="4-6-2-who-may-request-renewal"></a>
### 4.6.2 Who May Request Renewal


The Saudi National SSL does not support the renewal of CA Certificates or end entity subscriber Certificates, therefore no stipulation. Certificate renewals are treated like a new certificate request.

<a id="4-6-3-processing-certificate-renewal-requests"></a>
### 4.6.3 Processing Certificate Renewal Requests


The Saudi National SSL does not support the renewal of CA Certificates or end entity subscriber Certificates, therefore no stipulation.  Certificate renewals are treated like a new certificate request.

<a id="4-6-4-notification-of-new-certificate-issuance-to-subscriber"></a>
### 4.6.4 Notification of New Certificate Issuance to Subscriber


The Saudi National SSL does not support the renewal of CA Certificates or end entity subscriber Certificates, therefore no stipulation.  Certificate renewals are treated like a new certificate request.

<a id="4-6-5-conduct-constituting-acceptance-of-a-renewal-certificate"></a>
### 4.6.5 Conduct Constituting Acceptance of a Renewal Certificate


The Saudi National SSL does not support the renewal of CA Certificates or end entity subscriber Certificates, therefore no stipulation.  Certificate renewals are treated like a new certificate request.

<a id="4-6-6-publication-of-the-renewal-certificate-by-ca"></a>
### 4.6.6 Publication Of The Renewal Certificate by CA


The Saudi National SSL does not support the renewal of CA Certificates or end entity subscriber Certificates, therefore no stipulation.  Certificate renewals are treated like a new certificate request.

<a id="4-6-7-notification-of-certificate-issuance-by-the-ca-to-other-entities"></a>
### 4.6.7 Notification of Certificate Issuance by the CA to Other Entities


The Saudi National SSL does not support the renewal of CA Certificates or end entity subscriber Certificates, therefore no stipulation.  Certificate renewals are treated like a new certificate request.

<a id="4-7-certificate-re-key"></a>
## 4.7 Certificate Re-Key


Re-keying (key update) a Certificate consists of creating new Certificates with a different key pair while retaining other Subject information from the old Certificate, however, retaining the same validity period from the old certificate.
The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-7-1-circumstances-for-certificate-re-key"></a>
### 4.7.1 Circumstances for Certificate Re-key


The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-7-2-who-may-request-certification-of-a-new-public-key"></a>
### 4.7.2 Who May Request Certification of a New Public Key


The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-7-3-processing-certificate-re-keying-requests"></a>
### 4.7.3 Processing Certificate Re-keying Requests


The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-7-4-notification-of-re-keyed-certificate-issuance-to-subscriber"></a>
### 4.7.4 Notification of Re-Keyed Certificate Issuance to Subscriber


The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-7-5-conduct-constituting-acceptance-of-a-re-keyed-certificate"></a>
### 4.7.5 Conduct Constituting Acceptance of a Re-keyed Certificate


The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-7-6-publication-of-the-re-keyed-certificate-by-the-ca"></a>
### 4.7.6 Publication of the Re-keyed Certificate by the CA


The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-7-7-notification-of-certificate-issuance-by-the-ca-to-other-entities"></a>
### 4.7.7 Notification of Certificate Issuance by the CA to Other Entities


The Saudi National SSL does not support CA re-keys or end entity, subscriber re-keys, therefore no stipulation.  Certificate re-keys are treated like a new certificate request.

<a id="4-8-certificate-modification"></a>
## 4.8 Certificate Modification


Certificate modification means issuance of a new Certificate due to changes in the information in the Certificate other than the Subscriber Public Key.
The Saudi National SSL does not support forms of Certificate modification, therefore no stipulation.  Certificate Modification is treated like a new certificate request.

<a id="4-8-1-circumstances-for-certificate-modification"></a>
### 4.8.1 Circumstances for Certificate Modification


The Saudi National SSL does not support forms of Certificate modification, therefore no stipulation.  Certificate Modification is treated like a new certificate request.

<a id="4-8-2-who-may-request-certificate-modification"></a>
### 4.8.2 Who May Request Certificate Modification


The Saudi National SSL does not support forms of Certificate modification, therefore no stipulation.  Certificate Modification is treated like a new certificate request.

<a id="4-8-3-processing-certificate-modification-requests"></a>
### 4.8.3 Processing Certificate Modification Requests


The Saudi National SSL does not support forms of Certificate modification, therefore no stipulation.  Certificate Modification is treated like a new certificate request.

<a id="4-8-4-notification-of-new-certificate-issuance-to-subscriber"></a>
### 4.8.4 Notification of New Certificate Issuance To Subscriber


The Saudi National SSL does not support forms of Certificate modification, therefore no stipulation.  Certificate Modification is treated like a new certificate request.

<a id="4-8-5-conduct-constituting-acceptance-of-modified-certificate"></a>
### 4.8.5 Conduct Constituting Acceptance of Modified Certificate


The Saudi National SSL does not support forms of Certificate modification, therefore no stipulation.  Certificate Modification is treated like a new certificate request.

<a id="4-8-6-notification-of-certificate-issuance-by-the-ca-to-other-entities"></a>
### 4.8.6 Notification of Certificate Issuance by the CA to Other Entities


The Saudi National SSL does not support forms of Certificate modification, therefore no stipulation.  Certificate Modification is treated like a new certificate request.

<a id="4-9-certificate-revocation-and-suspension"></a>
## 4.9 Certificate Revocation and Suspension


A Certificate shall be revoked when the binding between the Subject and the Subject’s Public Key defined within a Certificate is no longer considered valid.

The Saudi National SSL publishes a revocation notice on its website if any issuing CA Certificate is revoked.

The CA notifies Subscribers of certificate revocation using any of the below methods:

-   Access to the CRL in the Repository
-   Access to the OCSP
-   Email notification to Subscriber (Such notification is deemed complete once NIC sends the email to the subscriber’s registered email address.)
-   If the revocation results from a Certificate Problem Report, the Reporter will also be notified of the revocation.

The Saudi National SSL does not support certificate suspension.

<a id="4-9-1-circumstances-for-revocation"></a>
### 4.9.1 Circumstances for Revocation


A Certificate must be revoked when the binding between the subject and the subject’s public key defined within the Certificate is no longer considered valid. Examples of circumstances that invalidate the binding are:

-   Identifying information or affiliation components of any names in the Certificate becomes invalid.
-   Privilege attributes asserted in the subscriber’s Certificate are reduced.
-   The subscriber can be shown to have violated the stipulations of its Subscriber Agreement.
-   There is reason to believe the private key has been compromised.
-   The subscriber or other authorized party asks for their Certificate to be revoked.

#### 4.9.1.1 Reasons for Revoking a Subscriber Certificate

The Saudi National SSL may revoke any Certificate at its sole discretion.

Revocation of a Subscriber Certificate is performed within twenty-four (24) hours under the following circumstances:

1.  The Subscriber requests via email to the Saudi National SSL to revoke the Certificate without specifying a CRLreason (CRLReason “unspecified (0)” which results in no reasonCode extension being provided in the CRL);
2.  The Subscriber notifies the Saudi National SSL that the original certificate request was not authorized and does not retroactively grant authorization (CRLReason \#9, privilegeWithdrawn);
3.  The Saudi National SSL obtains evidence that the Subscriber’s Private Key corresponding to the Public Key in the Certificate suffered a Key Compromise (CRLReason \#1, keyCompromise) or
4.  The Saudi National SSL obtains evidence that the validation of the domain authorization or control for any Fully-Qualified Domain Name in the Certificate should not be relied upon (CRLReason \#4, superseded).
5.  The Saudi National SSL is made aware of a demonstrated or proven method that exposes the Subscriber’s Private Key to compromise (CRLReason \#1, keyCompromise); methods have been developed that can easily calculate it based on the Public Key, at least the following precautions shall be implemented:
  -   In the case of Debian weak keys vulnerability (<https://wiki.debian.org/SSLkeys>), the CA shall reject all keys found at <https://github.com/cabforum/Debian‐weak‐keys/> for each key type (e.g. RSA, ECDSA) and size listed in the repository. For all other keys meeting the requirements of Section 6.1.5, with the exception of RSA key sizes greater than 8192 bits, the CA shall reject Debian weak keys.
  -   In the case of ROCA vulnerability, the CA shall reject keys identified by the tools available at <https://github.com/crocs‐muni/roca> or equivalent.
  -   In the case of Close Primes vulnerability (<https://fermatattack.secvuln.info/>), the CA shall reject weak keys which can be factored within 100 rounds using Fermat’s factorization method.

    or if there is clear evidence that the specific method used to generate the Private Key was flawed.

Revocation of a Subscriber Certificate will be performed within five (5) days under the following circumstances:

1.  The Certificate no longer complies with the requirements of Sections 6.1.5 and 6.1.6 (CRLReason \#4, superseded);
2.  The Saudi National SSL obtains evidence that the Certificate was misused (CRLReason \#9, privilegeWithdrawn);
3.  The Saudi National SSL is made aware that a Subscriber has violated one or more of its material obligations under the Subscriber Agreement (CRLReason \#9, privilegeWithdrawn).
4.  The Saudi National SSL is made aware of any circumstance indicating that the use of a Fully-Qualified Domain Name in the Certificate is no longer legally permitted (e.g., a court or arbitrator has revoked a Domain Name Registrant’s right to use the Domain Name, a relevant licensing or services agreement between the Domain Name Registrant and the Applicant has terminated, or the Domain Name Registrant has failed to renew the Domain Name) (CRLReason \#5, cessationOfOperation);
5.  The Saudi National SSL is made aware that a Wildcard Certificate has been used to authenticate a fraudulently misleading subordinate Fully-Qualified Domain Name (CRLReason \#9, privilegeWithdrawn);
6.  The Saudi National SSL is made aware of a material change in the information contained in the Certificate (CRLReason \#9, privilegeWithdrawn);
7.  The Saudi National SSL is made aware that the Certificate was not issued in accordance with the Baseline Requirements or the Saudi National SSL’s Certificate Policy and Certification Practice Statement (CRLReason \#4, superseded);
8.  The Saudi National SSL determines or is made aware that any of the information appearing in the Certificate is inaccurate (CRLReason \#9, privilegeWithdrawn);
9.  The Saudi National SSL’s right to issue Certificates under these Requirements expires or is revoked or terminated unless the Saudi National SSL has made arrangements to continue maintaining the CRL/OCSP Repository (CRLReason “unspecified (0)” which results in no reasonCode extension being provided in the CRL);
10.  Revocation is required by the Saudi National SSL’s Certificate Policy and Certification Practice Statement (CRLReason “unspecified (0)” which results in no reasonCode extension being provided in the CRL);
11. The Saudi National SSL receives a certified copy of the Subscribers death certificate (CRLReason \#5, cessationOfOperation);
12. The Saudi National SSL receives documentation that a subscriber who is a legal person has been deregistered or has ceased to exist (CRLReason \#5, cessationOfOperation).

Revocation of a Subscriber Certificate may also be performed within a reasonable period of time under the following circumstances:

1.  The Saudi National SSL receives notice or otherwise has become aware that the Subscriber has been added as a denied party or prohibited person to a blacklist or is operating from a prohibited destination under the laws of the Saudi National SSL’s jurisdiction of operation (CRLReason \#9, privilegeWithdrawn);
2.  The Saudi National SSL determines that the continued use of the Certificate is otherwise harmful to the business of the Saudi National SSL or third parties. When considering whether Certificate usage is harmful to the Saudi National SSL’s or a third party’s business or reputation, the Saudi National SSL will consider, among other things, the nature and number of complaints received, the identity of the complainant(s), relevant legislation in force, and responses to the alleged harmful use by the Subscriber (CRLReason \#9, privilegeWithdrawn).

#### 4.9.1.2 Reasons for Revoking a Subordinate/Issuing CA Certificate

The Saudi National SSL Root CA maintains controls to provide reasonable assurance that the Subordinate or Issuing CA Certificate is revoked within 7 days under one or more of the following circumstances as identified by the Saudi National SSL:

-   The Digital Certification General Manager, requests revocation in writing i.e., via email
-   The Digital Certification General Manager, notifies the CA PA that the original certificate request was not authorized and does not retroactively grant authorization
-   The Saudi National SSL obtains evidence that the Saudi National SSL CA’s Private Key corresponding to the Public Key in the Certificate suffered a Key Compromise or no longer complies with the requirements of Sections 6.1.5 and 6.1.6
-   The CA PA suspects or determines that revocation of a Certificate is in the best interest of the integrity of the Saudi National SSL;
-   The Subordinate CA requests revocation in writing;
-   The Subordinate CA notifies the Issuing CA that the original Certificate request was not authorized and does not retroactively grant authorization;
-   The Issuing CA obtains evidence that the Subordinate CA’s Private Key corresponding to the Public Key in the Certificate suffered a Key Compromise or no longer complied with the requirements of SSL Baseline Requirements Sections 6.1.5 and 6.1.6,
-   The Saudi National SSL obtains evidence that the Certificate was misused;
-   The Saudi National SSL is made aware that the Certificate was not issued in accordance with or that the Saudi National SSL CA has not complied with these 4.9.1.2, 6.1.5, 6.1.6 Baseline Requirements or the applicable CP and CPS;
-   The Saudi National SSL determines that any of the information appearing in the Certificate is inaccurate or misleading;
-   The Saudi National SSL ceases operations for any reason and has not made arrangements for another CA to provide revocation support for the Certificate;
-   The Saudi National SSL’s right to issue Certificates under these requirements expires or is revoked or terminated unless the Saudi National SSL CA has made arrangements to continue maintaining the CRL/OCSP Repository; or
-   Revocation is required by the Saudi National SSL CP and CPS.

Whenever the above circumstances occur, the associated CA Certificate is revoked and placed on a CRL. The Saudi National SSL publishes a revocation notice on its website <http://ssl.gov.sa/repository> and <http://crl.ssl.gov.sa/snsslrootca.crl> if any issuing CA Certificate (i.e., Saudi National SSL CA) is revoked.

<a id="4-9-2-who-can-request-revocation"></a>
### 4.9.2 Who Can Request Revocation


The Subscriber, RA, CA PA, authorized delegates of the Saudi National SSL, a legal, judicial, or regulatory agency in Saudi Arabia, or Issuing CA can initiate end entity, subscriber revocation.

The Saudi National SSL accepts revocation requests submitted via email to [support@nic.gov.sa](mailto:support@nic.gov.sa), using the Certificate Revocation form, available on the Saudi National SSL public repository. A revocation request may be accepted from an organization administrator who retains responsibility for the Private Key on behalf of a Subscriber or an affiliated organization named in the Certificate.

In the case of the Saudi National SSL CA Certificate, only the CA PA can request for revocation.

Additionally, Subscribers, Relying Parties, Application Software Suppliers, and other third parties may submit Certificate Problem Reports through email at [support@nic.gov.sa](mailto:support@nic.gov.sa), using the same Certificate Revocation form as for certificate revocation. The individual reporting the certificate problem (considered the Requester in the below) must provide their:

-   Certificate Serial Number
-   Certificate Distinguished Name
-   Description of the problem to be reported, and Reason for Revocation
-   Requester’s Full Name
-   Requester’s Contact Phone Number
-   Requester’s National ID
-   Requester’s Email Address
-   Requester’s Signature

Prior to performing any revocation following a request or a report, the Saudi National SSL will verify the authenticity of the revocation request or problem report.

The Saudi National SSL may also, at its own discretion, revoke Certificates.

<a id="4-9-3-procedure-for-revocation-request"></a>
### 4.9.3 Procedure for Revocation Request


Issuing CA Certificates:

When an authorized signatory of a CA requests a revocation, the revocation request may be submitted through the following:

-   A digitally signed revocation request verifiable with the public key contained in the Certificate to which the request refers and performance of an off-line request; or
-   An appropriately authorized person physically delivers a Certificate revocation request to the Saudi National SSL.

The CA PA may also request a CA Certificate revocation if necessary.

In processing a revocation request, the Saudi National Root CA will:

-   Revoke the Certificate on the Saudi National SSL Root CA, record the reason for the revocation, and maintain relevant documentation;
-   Generate a CRL (Certificate Revocation List) from the Saudi National SSL Root CA immediately;
-   Withdraw the Certificate from the Saudi National SSL Root CA website;
-   Issue a notice containing the Certificate details and the date and time of revocation to the Certificate subscriber;
-   Notify the CA that its Certificate has been revoked; and
-   Publish the revocation in the repository.

Once revoked, the serial number of the Certificate and the date and time will be added to the appropriate CRL at <http://crl.ssl.gov.sa/snsslrootca.crl>. CRL reason codes may be included. CRLs are published according to this CPS.

End Entity Certificates:

The primary method for requesting and authenticating revocation requests is through email using the Certificate Revocation form. Saudi National SSL CA advises requesters to secure communications through encryption. If email encryption is not an option, the requester must consider encrypting the sensitive data (e.g. Certificate Revocation Form).

Authentication of the revocation request from the Subscriber is done according to the process described in Section 3.4.

The Saudi National SSL records each request for revocation and authenticates the source, taking appropriate action to revoke the Certificate if the request is authentic and approved.

Once revoked, the serial number of the Certificate, date, and time are added to the appropriate CRL. CRL reason codes may be included. An up-to-date CRL will be issued in accordance with the stipulations detailed in section 4.9.7 of this CPS. Where OCSP services are provided, the OCSP Responder will be updated the moment the certificate status becomes revoked.

Subscribers, Relying Parties, Application Software Suppliers, and other third parties can report suspected Private Key Compromise, Certificate misuse, or other types of fraud, compromise, misuse, inappropriate conduct, or any other matter related to Certificates, through email at [support@nic.gov.sa](mailto:support@nic.gov.sa).

<a id="4-9-4-revocation-request-grace-period"></a>
### 4.9.4 Revocation Request Grace Period

Requests for revocation should be submitted to the Saudi National SSL within 24 hours after detection of the loss or compromise of the private key.  The Saudi National SSL assesses each request on a case-by-case basis and may extend the grace period if necessary.
Subscribers should inform Saudi National SSL of a key compromise within 48 hours following detection of the event.

<a id="4-9-5-time-within-which-ca-must-process-the-revocation-request"></a>
### 4.9.5 Time within which CA must Process the Revocation Request


The Saudi National SSL will begin investigating Certificate Problem Reports within twenty-four (24) hours of receipt of the report and provide a preliminary report on its findings to both the Subscriber and the entity who filed the Certificate Problem Report.

After reviewing the facts and circumstances, the Saudi National SSL will work with the Subscriber and any entity reporting the Certificate Problem Report or other revocation‐related notice to establish whether the Certificate will be revoked, and if so, a date on which the Saudi National SSL will revoke the Certificate.

The period from receipt of the Certificate Problem Report or revocation‐related notice to published revocation will not exceed the time frame outlined in Section 4.9.1.1 in the Baseline Requirements. The date selected by the Saudi National SSL considers the following criteria:

1.  The nature of the alleged problem (scope, context, severity, magnitude, risk of harm);
2.  The consequences of revocation (direct and collateral impacts to Subscribers and Relying Parties);
3.  The number of Certificate Problem Reports received about a particular Certificate or Subscriber;
4.  The entity making the complaint (for example, a complaint from a law enforcement official that a Web site is engaged in illegal activities should carry more weight than a complaint from a consumer alleging that they didn’t receive the goods they ordered); and
5.  Relevant legislation.

The Saudi National SSL CA and RAs maintains 24 x 7 ability to respond internally to a high-priority Certificate Problem Report through a report abuse channel and, where appropriate, forward such a complaint to law enforcement authorities, and/or revoke a Certificate that is the subject of such a complaint.

The Saudi National SSL will revoke certificates as quickly as practical upon receipt of a proper, complete, and authenticated revocation request. Section 4.9.1 states various circumstances under which the revocation request will be processed within either 24 hours, 5 days, 7 days, or within a reasonable period.

Revocation requests shall be processed before the next CRL is published, except those requests received within twelve hours of CRL issuance.

<a id="4-9-6-revocation-checking-requirement-for-relying-parties"></a>
### 4.9.6 Revocation Checking Requirement for Relying Parties

Prior to relying upon a Certificate, Relying Parties must validate the suitability of the Certificate to the purpose intended and ensure the Certificate is valid. Relying Parties will need to consult the CRL or OCSP information for each Certificate in the chain as well as validate that the Certificate chain itself is complete and follows IETF PKIX standards.
<a id="4-9-7-crl-issuance-frequency"></a>
### 4.9.7 CRL Issuance Frequency


The Saudi National SSL issues CRLs based on the frequencies described below.

For the status of Subscriber Certificates:

If the CA publishes a CRL, then the Saudi National SSL updates and re-issues CRLs at least once every seven days, and the value of the nextUpdate field must not be more than seven days beyond the value of the thisUpdate field.

For the status of the Issuing CA certificates:

The Saudi National SSL updates and re-issues CRLs at least (i) once every twelve months and (ii) within 24 hours after revoking a Subordinate/Issuing CA Certificate, and the value of the nextUpdate field must not be more than twelve months beyond the value of the thisUpdate field.

<a id="4-9-8-maximum-latency-of-crls"></a>
### 4.9.8 Maximum Latency of CRLs


For the status of Subscriber Certificates:
CRLs are posted to the Repository within 2 hours after generation.

For the status of the Issuing CA certificates:
CRLs are published in the repositories within 24 hours of Certificate revocation.

<a id="4-9-9-online-revocation-checkingstatus-availability"></a>
### 4.9.9 Online Revocation Checking/Status Availability


OCSP responders operated by the Saudi National SSL shall support the HTTP GET method, as described in RFC 6960 and/or RFC 5019.

The validity interval of an OCSP response is the difference in time between the thisUpdate and nextUpdate field, inclusive. For purposes of computing differences, a difference of 3,600 seconds shall be equal to one hour, and a difference of 86,400 seconds shall be equal to one day, ignoring leap-seconds.

The Saudi National SSL provides access to an OCSP Responder covering the certificates they issue via <http://ocsp.ssl.gov.sa>. OCSP responses are signed by an OCSP Responder, whose Certificate is signed by the Saudi National SSL Root CA/ the Saudi National SSL CA that issued the Certificate whose revocation status is being checked. In this case, the OCSP signing Certificate contains an extension of type id-pkix-ocsp-nocheck, as defined by RFC6960.

The Saudi National SSL Root CA updates information provided via an Online Certificate Status Protocol at least:

(i) every twelve months, and

(ii) within 24 hours after revoking a Subordinate CA Certificate.

The Saudi National SSL CA (Issuing CA) updates information provided via an Online Certificate Status Protocol at least every 4 hours, and information is available to relying parties within 2 hours of CRL publication. OCSP responses from this service have a maximum expiry of eight (8) hours.

The Saudi National SSL CA supports an OCSP capability using the GET method for Certificates.

The Saudi National SSL may monitor the OCSP responder for requests for “unassigned” serial numbers as part of its security response procedures.

A certificate serial is “assigned” if:

-   a Certificate or Precertificate with that serial number has been issued by the Saudi National SSL CA; or
-   a Precertificate with that serial number has been issued by a Precertificate Signing Certificate associated with the Saudi National SSL CA.

A certificate serial is “unassigned” if it is not “assigned”.

For the status of a Subscriber Certificate or its corresponding Precertificate:

1.  OCSP response is available (i.e. the responder must not respond with the “unknown” status) starting no more than 15 minutes after the Certificate or Precertificate is first published or otherwise made available.
2.  OCSP responses have a validity interval greater than or equal to eight hours and less than or equal to ten days.
3.  For OCSP responses with validity intervals less than sixteen hours, the Saudi National SSL provides an updated OCSP response prior to one-half of the validity period before the nextUpdate.
4.  For OCSP responses with validity intervals greater than or equal to sixteen hours, the Saudi National SSL provides an updated OCSP response at least eight hours prior to the nextUpdate, and no later than four days after the thisUpdate.

For the status of a Subordinate CA Certificate, the Saudi National SSL provides an updated OCSP response at least every twelve months, and within 24 hours after revoking the Certificate.

OCSP responses conforms to RFC6960 and/or RFC5019. OCSP responses are either:

1.  be signed by the CA that issued the Certificates whose revocation status is being checked, or
2.  be signed by an OCSP Responder which complies with the OCSP Responder Certificate Profile.

If the OCSP responder receives a request for the status of a certificate serial number that is “unassigned”, then the responder should not respond with a “good” status.

<a id="4-9-10-online-revocation-checking-requirements"></a>
### 4.9.10 Online Revocation Checking Requirements


No stipulation.

<a id="4-9-11-other-forms-of-revocation-advertisements-available"></a>
### 4.9.11 Other Forms of Revocation Advertisements Available


No stipulation.

<a id="4-9-12-special-requirements-related-to-key-compromise"></a>
### 4.9.12 Special Requirements Related To Key Compromise


The Saudi National SSL uses commercially reasonable efforts to notify potential related parties if it discovers or suspects the compromise of a private key. The Saudi National SSL will transition any revocation reason code in a CRL to “key compromise” upon discovery of such reason. Refer to 4.9.1

If the Saudi National SSL discovers or has a reason to believe that there has been a compromise of the private key of the Saudi National SSL Root CA or any other approved CA, the CA PA will (1) determine the scope of Certificates that must be revoked, (2) publish a new CRL at the earliest feasible time, (3) use reasonable efforts to notify subscribers and potential relying parties that there has been a key compromise, and (4) generate new CA key pair.

In the event of compromise of the Saudi National SSL Root CA Private Key used to sign SSL Issuing CA Certificates, the Saudi National SSL operations will as soon as is practically possible inform the Saudi National SSL CA that the private key may have been compromised. This includes cases where the Saudi National SSL PKI operations at its own discretion decides that evidence suggests a possible Key Compromise has taken place.

Where Key Compromise is not disputed, the Saudi National SSL Root CA will revoke Issuing CA Certificates within 24 hours and publish updated CRLs within 24 hours of creation.

<a id="4-9-13-circumstances-for-suspension"></a>
### 4.9.13 Circumstances for Suspension


The Saudi National SSL does not support the suspension of CA or end entity subscriber Certificates, therefore no stipulation.  The Repository must not include entries that indicate that a Certificate is suspended.

<a id="4-9-14-who-can-request-a-suspension"></a>
### 4.9.14 Who can Request a Suspension


Not applicable.

<a id="4-9-15-procedure-for-suspension-request"></a>
### 4.9.15 Procedure for Suspension Request


Not applicable.

<a id="4-9-16-limits-on-suspension-period"></a>
### 4.9.16 Limits on Suspension Period


Not applicable.

<a id="4-10-certificate-status-services"></a>
## 4.10 Certificate Status Services


<a id="4-10-1-operational-characteristics"></a>
### 4.10.1 Operational Characteristics


The Saudi National SSL provides a Certificate status service either in the form of a CRL Distribution Point, an OCSP responder, or both. These services are presented to Relying Parties within the Certificate, and the URLs to access the CRL and OCSP are provided in Section 2.2. of this CP and CPS.

Revocation entries on a CRL or OCSP Response are not removed until after the Expiry Date of the revoked Certificate.

CRLs are signed by the Saudi National SSL Root CA Private Key/ the Saudi National SSL CA Private Key.

<a id="4-10-2-service-availability"></a>
### 4.10.2 Service Availability


The Saudi National SSL operates and maintains its CRL and OCSP capability with resources sufficient to provide a response time of ten seconds or less under normal operating conditions.

The Saudi National SSL maintains an online 24 x 7 Repository that application software can use to automatically check the current status of all unexpired Certificates issued by the CA.

The Saudi National SSL maintains a continuous 24 x 7 ability to respond internally to a high-priority Certificate Problem Report (submitted via the email address in the Repository [support@nic.gov.sa](mailto:support@nic.gov.sa)).

<a id="4-10-3-optional-features"></a>
### 4.10.3 Optional Features


No stipulation.

<a id="4-11-end-of-subscription"></a>
## 4.11 End of Subscription


Subscribers may end their subscription to Certificate services by having their Certificate revoked or naturally letting it expire.

<a id="4-12-key-escrow-and-recovery"></a>
## 4.12 Key Escrow and Recovery


<a id="4-12-1-key-escrow-and-recovery-policy-and-practices"></a>
### 4.12.1 Key Escrow and Recovery Policy and Practices


The Saudi National SSL Root CA and The Saudi National SSL CA Private Keys are never escrowed.  The Saudi National SSL Root CA and The Saudi National SSL CA do not offer subscriber key escrow services.

<a id="4-12-2-session-key-encapsulation-and-recovery-policy-and-practices"></a>
### 4.12.2 Session key Encapsulation and Recovery Policy and Practices


No stipulation.

<a id="5-facility-management-and-operational-controls"></a>
# 5. Facility, Management, and Operational Controls


<a id="5-1-physical-controls"></a>

## 5.1 Physical Controls

The Saudi National SSL Root CA and The Saudi National SSL CA operate under physical and environmental security policies and procedures designed to provide reasonable assurance of the detection, deterrence and prevention of unauthorized physical access to CA-related facilities.

<a id="5-1-1-site-location-and-construction"></a>
### 5.1.1 Site Location and Construction


The CA systems are located in a dedicated high-security facility. The security of the location and operating premises has been implemented so that several layers of physical security prevent access to unauthorized persons. When combined with the physical security protection mechanisms such as guards and surveillance videos, the site location provides robust protection against unauthorized access to the CA equipment. A PKI cage protects the online CA systems, and barriers extend from the real floor to the real ceiling to prevent unauthorized access. The offline Root CA is located in secure zone under trusted, multi-person control. The data center is made of concrete and steel construction.

CA and RA operations are conducted within physically protected environments designed to detect and prevent unauthorized use, disclosure, or access to sensitive information and systems. The Saudi National SSL maintains multiple business resumption facilities for CA and RA operations. Business resumption facilities are protected with comparable physical and logical security controls. Business resumption facilities are at geographically disparate locations, so operations may continue if one or more locations are disabled.

<a id="5-1-2-physical-access"></a>
### 5.1.2 Physical Access


The Saudi National SSL shall ensure that the facilities used for Certificate life cycle management are operated in an environment that physically protects the services from Compromise through unauthorized access to systems or data. An authorized employee shall always accompany any unauthorized person entering a physically secured area. Physical protections shall be achieved through the creation of clearly defined security perimeters (i.e. physical barriers) around the systems hosting the CA operations. More details can be found in the Physical Access Policy and the Third-Party Cybersecurity Policy.

**Data Centers:**

For Root CA (offline CA):

The offline Root CA, when unused, the Root CA workstation and HSM are stored in a secure PKI safe in a data center under trusted, multi-person control including several layers of physical security. Root CA systems are located in a High-Security Zone (i.e., Zone 4) and in and offline state and air-gapped from all other networks. The physical security mechanisms for Saudi National SSL, at a minimum, are in place to:

-   Permit no unauthorized access to the cryptographic hardware and activation materials and use biometric access control;
-   Store all removable media and paper containing sensitive plain-text information in secure containers;
-   Monitor, either manually or electronically, for unauthorized intrusion at all times, and
-   Maintain and periodically inspect an access log.

For Issuing CA (online CA):

The Saudi National SSL CA system operates within a secure data center (PKI cage) that provides four layers of security to access sensitive hardware. A Closed-circuit TV (CCTV) surveillance system with digital recording is in place. Security guards also monitor access to the data center. Only authorized personnel are allowed into the data center, with multi-person Saudi National SSL PKI personnel accompanying any third party that needs access to the caged area housing the Saudi National SSL CA system.

Access control is managed via an electronic access control system with biometric access control at the PKI cage entry/exit points. At least two trusted persons are required for access to the PKI cage at all times. All successful/unsuccessful access to the PKI cage is logged.

**RA Operations Areas**

The Saudi National SSL RA Operations are protected against access from non-authorized individuals. Access to the building requires the use of an access card. The building security system logs access card use. The Saudi National SSL offices are equipped with biometric access as well as video cameras. The support and vetting areas are also access-controlled. The Saudi National SSL securely stores all removable media and paper containing sensitive information related to its CA or RA operations in secure cabinets/lockers.

<a id="5-1-3-power-and-air-conditioning"></a>
### 5.1.3 Power and Air Conditioning

The Saudi National SSL CA and RA systems maintain a backup power supply and sufficient environmental controls to protect the Saudi National SSL systems and allow the Saudi National SSL to automatically finish pending operations before a lack of power or air conditioning causes a shutdown.
The Saudi National SSL CA systems operate within a secure data center with redundant power and cooling systems. UPS and failover to power generator are in place during a power outage.
<a id="5-1-4-water-exposure"></a>
### 5.1.4 Water Exposure

The Saudi National SSL ensures that CA equipment and RA systems are installed to prevent and protect from exposure to water.
The Saudi National SSL CA systems are installed to prevent exposure to water (e.g., above ground or elevated/raised floors).  Leak detection systems have been installed to alert data center personnel.
<a id="5-1-5-fire-prevention-and-protection"></a>
### 5.1.5 Fire Prevention and Protection

The Saudi National SSL CA systems are housed in a facility with appropriate fire suppression and protection systems.  Fire suppression and protection systems have been implemented at the facilities housing the Saudi National SSL.
<a id="5-1-6-media-storage"></a>
### 5.1.6 Media Storage

The Saudi National SSL ensures that CA media is stored to protect it from accidental damage, environmental hazards, and unauthorized physical access (such as water, fire, electromagnetic, etc.). Media that contains audit, archive, or backup information is duplicated and stored in a location separate from the primary site.
Private key media is stored in sealed tamper-evident envelopes within dual custody safes inside secure facilities.
<a id="5-1-7-waste-disposal"></a>
### 5.1.7 Waste Disposal


The Saudi National SSL ensures that all media used for the storage of information is securely erased or destroyed before being released for disposal.

Sensitive media and documentation no longer needed for operations are destroyed using appropriate disposal processes. The Saudi National SSL CA systems ensure that paper documents and magnetic media containing sensitive or confidential information are securely disposed of by:

-   In the case of magnetic media:
    -   physical damage to or destruction of the asset;
    -   the use of an approved utility to wipe or overwrite magnetic media and
-   In the case of printed material:
    -   Shredding or destruction by an approved service.

<a id="5-1-8-off-site-backup"></a>
### 5.1.8 Off-site Backup

For the online CA i.e. Saudi National SSL CA, full system in conjunction with incremental backups of CAs, sufficient to recover from system failure, are made on at least a daily basis for full system backups and on at least an hourly basis for incremental backups.  CAs perform routine backups of critical system data, audit log data, and other essential business information.  For the offline Root CA, backups are typically performed when the Root CA is brought online via a key ceremony.

The backup facilities and procedures ensure that all essential business information, processes, and software can be recovered following a disaster or storage media failure.

Backup and recovery arrangements for individual systems are regularly tested to ensure that business continuity and disaster recovery plans are functional. Backup media are stored at a secure offsite location (at a location separate from the Certificate issuance equipment), with appropriate levels of physical and procedural security controls.  Transportation of backup tapes to/from the offsite storage facility are done using tamper-evident envelopes.
<a id="5-2-procedural-controls"></a>
## 5.2 Procedural Controls

<a id="5-2-1-trusted-roles"></a>
### 5.2.1 Trusted Roles


The Saudi National SSL Trusted Persons include all employees, contractors, and consultants that have access to or control authentication and/or cryptographic operations. The trusted roles are distributed such that no single person can circumvent the security of the Saudi National SSL system. The functions performed in these roles form the basis of trust for all uses of the Saudi National SSL.

A trusted role is one whose incumbent performs functions that can introduce security problems if not carried out properly, whether accidentally or maliciously. The people selected to fill these roles must be extraordinarily responsible, or the integrity of the PKI is weakened. The functions performed in these roles form the basis of trust for all uses of the PKI. The following are the trusted roles for the Saudi National SSL:

-   **CA Master**
    -   Starting and stopping CA services
    -   Generating and backing up CA keys
    -   Backing up and restoring the database
    -   Risk Assessment
    -   Disaster recovery
-   **CA Officer**
    -   Verifying the accuracy of the information included in Certificates
    -   Executing the issuance of Certificates
    -   Executing the renewal of Certificates
    -   Executing the revocation of Certificates
-   **CA Administrator**
    -   Installation, configuration, and maintenance of the CA hardware and software
    -   Generating and backing up CA keys
    -   Establishing and maintaining CA systems accounts
    -   Configuring Certificate profiles or templates and audit parameters
-   **CA Operator**
    -   Daily maintenance of system equipment
    -   System backup and recovery operations
    -   Storage media renewal
-   **CA Auditor**
    -   Reviewing, maintaining, and archiving audit logs
    -   Performing or overseeing internal compliance audits to ensure that the CA is operating in accordance with associated CPS
    -   Compliance Reporting

The Saudi National SSL shall maintain lists, including names, organizational charts, and contact information for those who act in trusted roles and make them available during compliance audits.
<a id="5-2-2-number-of-persons-required-per-task"></a>
### 5.2.2 Number of Persons Required per Task


The Saudi National SSL requires multiple persons for critical CA tasks (e.g., Key Pair generation, backup, and recovery) so that any malicious activity would require collusion. All participants serve in a trusted role as defined in Section 5.2.1 above.

The Saudi National SSL ensures the separation of duties for critical CA functions to prevent one person from maliciously using the PKI systems without detection. Each user’s system access is limited to those actions they are required to perform to fulfil their responsibilities. Separate individuals fill each of the roles specified in the SSL PKI Trusted Roles document. This provides maximum security and allows the greatest degree of checks and balances over the system's operation.

A single person may be sufficient to perform tasks associated with a role, except for activating the CA private key. Activation of the Saudi National SSL Root CA and Saudi National SSL CA private keys requires actions by at least two trusted individuals. At a minimum, two individuals, using split knowledge and ownership techniques such as twin passwords and tokens, perform any CA system start-up, CA system shutdown, key backup, or critical recovery operation.

<a id="5-2-3-identification-and-authentication-for-each-role"></a>
### 5.2.3 Identification and Authentication for Each Role


An individual identifies and authenticates himself before being permitted to perform any actions set forth above for that role or identity.  Before appointing a person to a trusted role, the Saudi National SSL runs a background check for identity verification and criminal records.
For CA systems, Certificates stored on password-protected tokens are used by users in trusted roles for authentication.
All trusted roles require multi-factor authentication whenever possible.
<a id="5-2-4-roles-requiring-separation-of-duties"></a>
### 5.2.4 Roles Requiring Separation of Duties


When required, as set forth below, role separation may be enforced either by the Saudi National SSL equipment, procedurally, or by both means.

Within the Saudi National SSL, trusted individuals may assume more than one role except:
- Individuals who assume a Registration Authority role may not assume an Administrator role; and
- Individuals who assume an Audit Administrator role shall not assume any other role.
- Under no circumstances shall any of the roles perform their compliance auditor function.

Individual CA personnel are specifically designated to the trusted roles defined in Section 5.2.1 above and it is not permitted for any one person to serve in more than one operational trusted role at the same time.

No individual is assigned more than one identity when accessing CA equipment.
<a id="5-3-personnel-controls"></a>
## 5.3 Personnel Controls

<a id="5-3-1-qualifications-experience-and-clearance-requirements"></a>
### 5.3.1 Qualifications, Experience, and Clearance Requirements


The Saudi National SSL employs a sufficient number of personnel who possess the knowledge, experience, and qualifications necessary for the offered services as appropriate to the job function.

Trusted roles and responsibilities are documented and include skills and experience requirements in job descriptions. The job descriptions include skills and experience requirements.

Personnel are appointed to become Trusted Persons based on a combination of their background, qualifications, training, or experience needed to perform their prospective job responsibilities competently and satisfactorily.

All persons filling trusted roles are selected based on skills, experience, loyalty, trustworthiness, and integrity. CA Master trusted roles must be held by citizens of the Kingdom of Saudi Arabia. The requirements governing the qualifications, selection, and oversight of individuals who operate, manage, oversee, and audit the CA are outlined in the SSL PKI Trusted Roles and PKI Organization Structure documents. While performing any critical operation, the Saudi citizen should hold one of the trusted roles.

Personnel appointed to trusted roles in section 5.2.1:

-   Have completed an appropriate training program;
-   Have demonstrated the ability to perform their duties;
-   Be trustworthy;
-   Have no other duties that would interfere or conflict with their duties for the trusted role;
-   Have not been previously relieved of duties for reasons of negligence or non-performance of duties;
-   Have not been denied a security clearance or had a security clearance revoked for cause;
-   Have not been convicted of a serious crime or other offense which affects their suitability for the position; and

Be appointed in writing by an approving authority.

Further details are included in the SSL PKI Personnel Security Policy.

<a id="5-3-2-background-check-and-clearance-procedures"></a>
### 5.3.2 Background Check and Clearance Procedures


Prior to the engagement of any person in the Certificate Management Process, whether as an employee, agent, or an independent contractor of the Saudi National SSL, the Saudi National SSL verifies the identity and trustworthiness of such person.

All Saudi National SSL personnel in trusted roles are free from conflicting interests that might prejudice the impartiality of the CA operations. The Saudi National SSL does not appoint to a trusted role any person who is known to have a conviction for a serious crime or another offence, if such conviction affects his/her suitability for the position.

The Saudi National SSL conducts background investigations for all Saudi National SSL personnel, including trusted roles and management positions. The background check takes into account the following:

-   Employment
-   Availability of satisfactory character reference, i.e., one business and one personal;
-   A check (for completeness and accuracy) of the applicant’s CV;
-   Place of residence
-   Confirmation of claimed academic and professional qualifications;
-   Independent identity checks (National ID card, Passport, or similar document);
-   Interviews with references are done as required; and
-   More detailed checks, such as security clearance.

Persons fulfilling Trusted Roles pass a background check, comprising identity verification and criminal record checks. CAs have a process in place to ensure employees undergo security clearance regularly for personnel holding trusted roles.

<a id="5-3-3-training-requirements"></a>
### 5.3.3 Training Requirements


The Saudi National SSL personnel receive appropriate training. Such training addresses security requirements, operational responsibilities, and associated procedures.

The Saudi National SSL provides proper training to all personnel performing duties with respect to the operation of the Saudi National SSL Root CA, Issuing CA, CA Repositories, Information verification and revocation mechanisms. Training covers the following aspects but is not limited to;

-   Basic PKI knowledge
-   PKI policies, procedures, and Information Security concepts;
-   Authentication and vetting procedures;
-   Common threats to the information verification process (including phishing and other social engineering tactics);
-   All PKI software versions in use on the CA, Repositories, and revocation systems;
-   All PKI duties that the personnel are expected to perform;
-   CA Operational procedures
-   Disaster recovery and business continuity procedures; and
-   The meaning and effect of the Saudi National SSL CP and CPS.

The Saudi National SSL requires all Validation Specialists to pass an examination provided by the Saudi National SSL on the information verification requirements outlined in the Baseline Requirements.

Documentation of all personnel who received training and the level of training completed are maintained.

The Saudi National SSL maintains records of such training performed and ensures that personnel entrusted with Validation Specialist duties maintain a skill level that enables them to perform such duties satisfactorily.

The Saudi National SSL documents that each Validation Specialist possesses the skills required by a task before allowing the Validation Specialist to perform that task.

Further details are included in the SSL PKI Personnel Security Policy.

<a id="5-3-4-retraining-frequency-and-requirements"></a>
### 5.3.4 Retraining Frequency and Requirements


All personnel in Trusted roles maintain skill levels consistent with the Saudi National SSL and RA’s training and performance programs.  Individuals in trusted roles are aware of changes in the Saudi National SSL or RA operations, as applicable.  Individuals must be retrained when any significant change to the operations is required.
Refresher training are conducted as and when required.
<a id="5-3-5-job-rotation-frequency-and-sequence"></a>
### 5.3.5 Job Rotation Frequency and Sequence


The Saudi National SSL ensures that any change in the staff will not affect the service's operational effectiveness or the system's security.
<a id="5-3-6-sanctions-for-unauthorized-actions"></a>
### 5.3.6 Sanctions for Unauthorized Actions


Appropriate disciplinary sanctions are applied to personnel violating provisions and policies within the CP and CPS, or CA-related operational procedures. Further details are included in the SSL PKI Personnel Security Policy.

<a id="5-3-7-independent-contractor-requirements"></a>
### 5.3.7 Independent Contractor Requirements


Contractor personnel in trusted roles are subjected to the same security controls, verification, and training processes as permanent CA personnel, as stated in the Saudi National SSL CP and CPS.
Contractor personnel employed to perform functions pertaining to the CA are subject to the same sanctions as other personnel as outlined in Section 5.3.6.
<a id="5-3-8-documentation-supplied-to-personnel"></a>
### 5.3.8 Documentation Supplied to Personnel


The Saudi National SSL makes available to its personnel its CP and CPS, and any relevant SSL PKI Operational Policy and Procedure documents required to perform their jobs.
<a id="5-4-audit-logging-procedures"></a>
## 5.4 Audit Logging Procedures

<a id="5-4-1-types-of-events-recorded"></a>
### 5.4.1 Types of Events Recorded


Audit logs are generated for events relating to the security and services of the Saudi National SSL, including but not limited to Certificate Systems, Certificate Management Systems, RA systems, the Saudi National SSL Root CA, and the Saudi National SSL CA. The security audit logs for each auditable event defined in this section are maintained in accordance with the SSL PKI Logging, Audit Recording, and Archiving Policy. Where possible, the audit logs will be automatically generated. Where this is not possible, a logbook, signed scripts, paper form, or other physical mechanism will be used. The security audit logs, both electronic and non-electronic, will be retained and made available during compliance audits.

The Saudi National SSL ensures all events relating to the following are logged in a manner that ensures traceability to a person in a trusted role for any action required for CA services:

1. CA key lifecycle management events  
2. CA and Subscriber Certificate lifecycle management events  
3. Security events  

The Saudi National SSL CA records at least the following events:

1. CA key lifecycle management events, including:	
		
	1. Key generation, backup, storage, recovery, archival, and destruction  
		- Withdrawal of keying material from service  
		- Identity of the entity authorizing a key management operation  
		- Identity of the entity handling any keying material (such as key components or keys stored in portable devices or media)  
		- Compromise of a private key  

	2. Cryptographic device lifecycle management events:
		- Device receipt and installation  
		- Placing into or removing a device from storage  
		- Device activation and usage  
		- Device changes in the state of use  

2. CA and Subscriber Certificate lifecycle management events, including:
		
		1. Certificate requests, renewal, and revocation  
		2. Issuance of Certificates  
		3. All verification activities stipulated in this CP and CPS  
		4. Acceptance and rejection of certificate requests  
		5. Generation of Certificate Revocation Lists  
		6. Signing of OCSP Responses  
		7. Introduction of new Certificate Profiles and retirement of existing Certificate Profiles  

3. Security events, including:
 
 		1. Successful and unsuccessful PKI system access attempts  
 		2. PKI and security system actions performed  
 		3. Security profile changes  
 		4. Installation, update, and removal of software on a Certificate System  
 		5. System crashes, hardware failures, and other anomalies  
 		6. Relevant router and firewall activities (as described in Section 5.4.1.1)  
 		7. Entries to and exits from the CA facility  

At a minimum, each audit record includes the following (either recorded automatically or manually) elements:

- Date and time of the entry  
- Identity of the person or entity making the journal entry  
- Description of the entry  



<a id="5-4-1-1-router-and-firewall-activities-logs"></a>
### 5.4.1.1 Router and firewall activities logs


At a minimum, logging of router and firewall activities shall include:

-   Successful and unsuccessful login attempts to routers and firewalls;
-   Logging of all administrative actions performed on routers and firewalls, including configuration changes, firmware updates, and access control modifications;
-   Logging of all changes made to firewall rules, including additions, modifications, and deletions;
-   Logging of all system events and errors, including hardware failures, software crashes, and system restarts.

<a id="5-4-2-frequency-of-processing-log"></a>
### 5.4.2 Frequency of Processing Log

Audit logs shall be reviewed at least monthly using a documented process. Unauthorized or suspicious activity detected during the reviews is investigated.
Any important operation on the Saudi National SSL Root CA is conducted through documented CA ceremony scripts which are witnessed by the Audit Administrator at a minimum.
<a id="5-4-3-retention-period-for-audit-log"></a>
### 5.4.3 Retention Period for Audit Log


The Saudi National SSL retains all system-generated (electronic) and manual audit records for at least two (2) years from the date of creation or held for a period of time as appropriate to provide necessary legal evidence in accordance with applicable legislation:

1.  CA Certificate and key lifecycle management event records (as outlined in Section 5.4.1 (1)) after the later occurrence of:
    1.  the destruction of the Saudi National SSL Root CA or the Saudi National SSL CA Private Key; or
    2.  the revocation or expiration of the final CA Certificate in that set of Certificates that have an X.509v3 basicConstraints extension with the cA field set to true and which share a common Public Key corresponding to the Saudi National SSL Private Key;
2.  Subscriber Certificate lifecycle management event records (as outlined in Section 5.4.1 (2)) after the expiration of the Subscriber Certificate;
3.  Any security event records (as outlined in Section 5.4.1 (3)) after the event.

Further details are included in the SSL PKI Logging, Audit Recording and Archiving Policy.

<a id="5-4-4-protection-of-audit-log"></a>
### 5.4.4 Protection of Audit log

The Saudi National SSL protects the electronic audit log system and audit information captured electronically or manually from unauthorized viewing, modification, deletion, or destruction.  The audit logs are protected in a manner to ensure they cannot be deleted or destroyed (except for transfer to long-term media) for the duration of their retention period.
Only authorized trusted individuals are able to perform any operations, such as viewing, archiving or transfer to backup media, without modifying integrity, authenticity and confidentiality of the data.
Current and archived audit logs shall be maintained in a form that prevents their modification, substitution, or unauthorized destruction.
<a id="5-4-5-audit-log-backup-procedures"></a>
### 5.4.5 Audit Log Backup Procedures

Saudi National SSL shall back up all audit logs.  The Saudi National SSL shall ensure that audit logs are backed-up to a secure off-site location, under the control of an authorized trusted role, and that the audit log backup data should be protected to the same degree as production data.
For online CA systems, the Saudi National SSL backs up all audit logs and summaries. Audit logs are backed up using an online backup mechanism to the disaster recovery site, and at least once a month they are backed up to tape and taken to a vault for storage.
For the Saudi National SSL Root CA, backups are taken each time the Root CA is brought online which is typically through a key generation ceremony and back up procedures written as part of the key generation script.
<a id="5-4-6-audit-collection-system-internal-vs-external"></a>
### 5.4.6 Audit Collection System (Internal vs. External)

No stipulation.
<a id="5-4-7-notification-to-event-causing-subject"></a>
### 5.4.7 Notification to Event-Causing Subject

No stipulation.
<a id="5-4-8-vulnerability-assessments"></a>
### 5.4.8 Vulnerability Assessments


The Saudi National SSL performs routine vulnerability assessments of security controls. covering all CA systems related to Certificate issuance products and services.

Internal and external vulnerability scans are conducted at least quarterly. Results are reviewed and high and critical vulnerabilities are remediated with 96 hours of discovery. In the event that the issue cannot be mitigated with 96 hours, the issue must be documented with justification of the delay and a timeline for completion.

Annually, the Saudi National SSL undergoes a penetration test on the Saudi National SSL’s Certificate Systems, and after significant infrastructure or application upgrades or modifications.

Annually, the Saudi National SSL performs a risk assessment that:

1.  Identifies foreseeable internal and external threats that could result in unauthorized access, disclosure, misuse, alteration, or destruction of any Certificate data or Certificate management processes;
2.  Assesses the likelihood and potential damage of these threats, taking into consideration the sensitivity of the Certificate data and Certificate management processes; and
3.  Assesses the sufficiency of the policies, procedures, information systems, technology, and other arrangements that the Saudi National SSL has in place to counter such threats.

Based on the risk assessment, a security plan is developed, implemented, and maintained consisting of security procedures, measures, and products designed to achieve the objectives set forth above and to manage and control the risks identified during the risk assessment.

<a id="5-5-records-archival"></a>
## 5.5 Records Archival


All records related to auditable events defined in Section 5.4.1 are archived.

The Saudi National SSL complies with all record retention policies that apply by law and are retrieved as necessary by request of authorized parties.

In addition to possible regulatory stipulations, a risk assessment shall be performed to determine the appropriate length of time to retain archived audit logs.

The Saudi National SSL maintains archived audit logs at a secure off-site location for a predetermined period as determined by risk assessment and legal requirements.
<a id="5-5-1-types-of-events-archived"></a>
### 5.5.1 Types of Events Archived


The Saudi National SSL shall archive all audit logs (as outlined in Section 5.4.1). Additionally, the Saudi National SSL shall archive the following:

1.  Documentation related to the security of the Saudi National SSL Certificate Systems, Certificate Management Systems, the RA system, the Saudi National SSL Root CA System, the Saudi National SSL CA system; and
2.  Documentation related to the Saudi National SSL’s verification, issuance, and revocation of Certificate requests and Certificates.

Saudi National SSL archive records shall be sufficiently detailed to establish the proper operation of the Saudi National SSL or the validity of any Certificate (including those revoked or expired) issued by the Saudi National SSL. The Saudi National SSL shall make these audit logs available to its Qualified Auditor upon request.

<a id="5-5-2-retention-period-for-archive"></a>
### 5.5.2 Retention Period for Archive


Archived audit logs (as outlined in Section 5.5.1 shall be retained for at least two (2) years from their record creation timestamp or as long as they are required to be retained per Section 5.4.3, whichever is longer.

Additionally, the Saudi National SSL shall retain, for at least two (2) years:

1. All archived documentation related to the security of Certificate Systems, Certificate Management Systems, the RA system, the Saudi National SSL Root CA System, and the Saudi National SSL CA system (as outlined in Section 5.5.1); and  

2. All archived documentation relating to the verification, issuance, and revocation of Certificate requests and Certificates (as outlined in Section 5.5.1) after the later occurrence of:  

   1. Such records and documentation were last relied upon in the verification, issuance, or revocation of Certificate requests and Certificates; or  
   2. The expiration of the Subscriber Certificates relying upon such records and documentation.  

<a id="5-5-3-protection-of-archive"></a>
### 5.5.3 Protection of Archive


Archive records are stored at a secure location and are maintained in a manner that prevents unauthorized modification, substitution, or destruction.  Only authorized individuals shall be permitted to review the archive. The archive's contents shall not be released except as determined by the Saudi National SSL CA PA, or as required by law. Records and information relevant to using and relying on a Certificate shall be archived. Archive media shall be stored separately from the component in a secure storage facility. Any secondary site must provide equivalent protection and access controls as the primary site.
<a id="5-5-4-archive-backup-procedures"></a>
### 5.5.4 Archive Backup Procedures


No stipulation.
<a id="5-5-5-requirements-for-time-stamping-of-records"></a>
### 5.5.5 Requirements for Time-Stamping of Records


Irrespective of timestamping methods, all logs have data indicating the date and time at which the event occurred.

The online system time of all servers is synchronized with a Network Time Protocol (NTP) service. Further, a procedure is in place that checks and corrects drift in the real-time clock.

For the offline Saudi National SSL Root CA, during the CA key ceremony, the system date and time is checked and adjusted accordingly based on local time or an alternate time source. Subsequent to the initial key ceremony, upon bringing the Saudi National SSL Root CA online, the system date and time is checked and adjusted based on local time or an alternate time source agreed to by the Saudi National SSL.
<a id="5-5-6-archive-collection-system-internal-or-external"></a>
### 5.5.6 Archive Collection System (Internal or External)


All archive records are collected from internal systems and processes.
<a id="5-5-7-procedures-to-obtain-and-verify-archive-information"></a>
### 5.5.7 Procedures to Obtain and Verify Archive Information


Media storing of CA archive information is checked upon creation. Only authorized CA equipment, trusted roles, and other authorized persons can access the archive.  Email requests to obtain archive information are coordinated by people in trusted roles (i.e., CA system administrator, General Manager, and authorized delegates) and approved by the CA PA.
<a id="5-6-key-changeover"></a>
## 5.6 Key Changeover


Towards the end of each private key’s lifetime, in accordance with Section 6.3.2, a new CA signing key pair is commissioned by the Saudi National SSL and all subsequently issued Certificates and CRLs are signed with the new private signing key. Both keys may be concurrently active.

Root CA Private Keys used to sign previous Saudi National SSL CA Certificates are maintained until such time as all Saudi National SSL CA Certificates have expired.

Issuing CA Private Keys used to sign previous Subscriber Certificates are maintained until all Subscriber Certificates have expired.

Certificate Subject information may also be changed and Certificate profiles may be altered to adhere to best practices.

The corresponding new CA Certificate is provided to Subscribers and relying parties through the online repository at <http://ssl.gov.sa/repository>.

<a id="5-7-compromise-and-disaster-recovery"></a>
## 5.7 Compromise and Disaster Recovery

<a id="5-7-1-incident-and-compromise-handling-procedures"></a>
### 5.7.1 Incident and Compromise Handling Procedures


The Saudi National SSL has an Incident Response Plan and a Disaster Recovery Plan.

The Saudi National SSL has documented business continuity and disaster recovery procedures designed to notify and reasonably protect Application Software Suppliers, Subscribers, and Relying Parties in the event of a disaster, security compromise, or business failure. The Saudi National SSL is not required to disclose its business continuity plans publicly but makes its business continuity plan and security plans available to the Saudi National SSL’s auditors upon request. The Saudi National SSL annually tests, reviews, and updates these procedures.

The business continuity plan must include:

1.  The conditions for activating the plan,
2.  Emergency procedures,
3.  Fallback procedures,
4.  Resumption procedures,
5.  A maintenance schedule for the plan;
6.  Awareness and education requirements;
7.  The responsibilities of the individuals;
8.  Recovery time objective (RTO);
9.  Regular testing of contingency plans.
10.  The CA’s plan to maintain or restore the CA’s business operations in a timely manner following interruption to or failure of critical business processes
11.  A requirement to store critical cryptographic materials (i.e., secure cryptographic device and activation materials) at an alternate location;
12. What constitutes an acceptable system outage and recovery time
13. How frequently backup copies of essential business information and software are taken;
14. The distance of recovery facilities to the CA’s main site; and
15. Procedures for securing its facility to the extent possible during the period of time following a disaster and prior to restoring a secure environment either at the original or a remote site.

<a id="5-7-2-computing-resources-software-andor-data-are-corrupted"></a>
### 5.7.2 Computing Resources, Software, and/or Data Are Corrupted

The Saudi National SSL maintains backup copies of hardware, system, databases, and private keys to rebuild the CA capability in case of software and/or data corruption.  In the event of the corruption of computing resources, software, and/or data, such an occurrence is reported to Saudi National SSL management, and the Incident Management Policy and Incident Management Procedures are enacted. Such procedures require appropriate escalation, incident investigation, and incident response. The Saudi National SSL’s key compromise or related Business Continuity procedures will be enacted if necessary.

If any equipment is damaged or rendered inoperative, but the Private Keys are not destroyed, the operation should be re-established as quickly as possible, giving priority to the ability to generate Certificate status information according to the Saudi National SSL Disaster Recovery Plan.
<a id="5-7-3-recovery-procedures-after-key-compromise"></a>
### 5.7.3 Recovery Procedures After Key Compromise


If the Saudi National SSL Root CA or Saudi National SSL CA signature key is compromised, lost or stolen, or suspected to be compromised, the procedure outlined in this section is carried out:

1.  The Digital Certification General Manager immediately notifies the CA PA and Certificate Authorities Department of the CA Private Key compromise by:
    1.  meeting in person with the CA PA and Certificate Authorities Department or authorized CA PA delegate; or
    2.  sending an email to all CA PA members and Certificate Authorities Department ; or
    3.  contacting by telephone the CA PA or authorized CA PA delegate and Certificate Authorities Department.
2.  The CA PA and Certificate Authorities Department convene an emergency meeting.
3.  The CA PA investigates the cause of compromise or loss and what measures are to be taken to avoid recurrence with Certificate Authorities Department.
4.  Notification is sent to Certificate Authorities Department and relying parties to remove the self-signed certificates from applicable trust stores
5.  All Subscribers who have been issued a Certificate will be notified via email at the earliest feasible opportunity, but within 24 hours.
    -   The CA PA organizes the termination of the compromised Saudi National SSL Root CA or Saudi National SSL CA in accordance with the procedure outlined in section 5.8 with Certificate Authorities Department.
6.  The CA PA directs the Certificate Authorities Department to generate a new CA Key Pair.

<a id="5-7-4-business-continuity-capabilities-after-a-disaster"></a>
### 5.7.4 Business Continuity Capabilities after a Disaster


The Saudi National SSL has developed a robust Business Continuity Management System for critical PKI services to provide the minimum acceptable level of assurance to its subscribers for service availability.

All Saudi National SSL critical infrastructure equipment at the primary site has built-in hardware fault tolerance and is configured to be highly available with auto-failover switching. The Saudi National SSL maintains copies of backup media and infrastructure system software, including PKI services-related critical data, database records for all Certificates issued, and audit-related data, at its offsite business continuity and disaster recovery storage facilities.

The Saudi National SSL Business Continuity Management System (BCMS) demonstrates the capability to restore or recover critical PKI services at the primary site within twenty-four (24) hours in the event of service(s) non-availability.

Business Continuity Management components at the Saudi National SSL are regularly tested, verified, and updated to be operational to address crises during a disruption. For security reasons, details of these plans are not publicly available.

Refer to 5.7.1 for more details related to the business continuity plan.
<a id="5-8-ca-or-ra-termination"></a>
## 5.8 CA or RA Termination


The CA PA is authorized to terminate the Saudi National SSL Root CA or the Saudi National SSL CA for any reason whatsoever.

When it is necessary to terminate operation of a Saudi National SSL CA system, the impact of the termination is minimized as much as possible in light of the prevailing circumstances. This includes:

1.  Providing practicable and reasonable prior notice to all Subscribers;
2.  Assisting with the orderly transfer of service, and operational records, to a successor CA, if any;
3.  Preserving all records for a minimum of two (2) years or as required by this CPS, whichever is longer; and
4.  Revoking all Certificates issued by the CA no later than at the time of termination.

In the event of termination of the Saudi National SSL Root CA, before terminating its CA services, the Saudi National SSL will:

1.  Provide notice and information about the termination in writing via email to its Subscribers (i.e., the Saudi National SSL CA), Relying parties and by posting such information in a prominent manner on the Saudi National SSL publication website <http://ssl.gov.sa/repository> as stated in section 2.2 and notified to remove the Saudi National SSL Root CA Certificate from those Parties’ trust anchor stores.
2.  If the Saudi National SSL Root CA Private keys are still available:
-   All CA Certificates that have been issued by the Root CA are revoked
-   A final Root CA CRL is issued and published
-   All copies of the Saudi National SSL Root CA private keys (including backup copies) are destroyed securely via zeroization of the HSM.
3.  A copy of the Saudi National SSL Root CA logs are retained and archived as per section 5.5 with a copy securely provided to the CA PA.
4.  The Saudi National SSL PA will determine whether a new Root CA will need to be established. If determined that a new Root CA is to be established, the CA PA will schedule with the Certificate Authorities Department a date/time to establish the new Root CA in accordance with this CP and CPS. All Subscribers of the terminated Root CA (i.e., the Saudi National SSL CA) are contacted by the CA PA to determine if a new Certificate should be issued by the new Root CA. If so, the standard enrolment process is followed as per this CP and CPS.

In the event of termination of the Saudi National SSL CA or RA, the Saudi National SSL CA provides 90 days’ notice to all Subscribers prior to the termination, and certificates will be revoked at the end of the 90-day notice period. In addition, the Saudi National SSL CA will:

1.  Stop delivering Certificates according to this CP and CPS;
2.  Revoke the CA certificates
3.  Archive all audit logs and other records prior to termination;
4.  Destroy all Private Keys upon termination;
5.  Ensure archive records are transferred to an appropriate authority to be determined at the time by the CA PA, such as another Saudi National SSL CA that delivers identical services;
6.  Use secure means to notify Subscribers and software platform providers to delete all trust anchors and
7.  Notify relevant regulatory authorities that require reporting of termination.
8.  The Saudi National SSL PA will determine whether a new CA will need to be established. If determined that a new CA is to be established, the CA PA will schedule with the Certificate Authorities Department a date/time to establish the new CA in accordance with this CP and CPS. All Subscribers of the terminated CA (i.e., the Saudi National SSL CA) are contacted by the CA PA to determine if new Certificates should be issued by the new CA. If so, the standard enrolment process is followed as per this CP and CPS.

<a id="6-technical-security-controls"></a>
# 6. Technical Security Controls

<a id="6-1-key-pair-generation-and-installation"></a>
## 6.1 Key Pair Generation and Installation

<a id="6-1-1-ca-key-pair-generation"></a>
### 6.1.1 CA Key Pair Generation


The Saudi National SSL Root CA and the Saudi National SSL CA key generation procedures are documented.

The Saudi National SSL Root CA and the Saudi National SSL CA have:

1.  generated their CA keys in a physically secured environment as described in Section 5.1;
2.  generated their CA keys using personnel in trusted roles under the principles of multiple person control and split knowledge;
3.  generated their CA keys within cryptographic modules meeting the applicable technical and business requirements as specified in Section 6.2;
4.  logged their CA key generation activities.
5.  maintained effective controls to provide reasonable assurance that their Private Keys were generated and protected in conformance with the procedures described in the Certificate Policy and Certification Practice Statement, and (if applicable) its Key Generation Script; and
6.  witnessed by a qualified independent auditor.

For CA Key Pairs created for CAs operated and controlled by the Saudi National SSL (which operates the Root CA), the Saudi National SSL have:

1.  prepared and follow a Key Generation Script and
2.  had a Qualified Auditor witness the Root CA Key Pair generation process or record a video of the entire Root CA Key Pair generation process.
3.  had a Qualified Auditor issue a report opining that the CA followed its key ceremony during its Key and Certificate generation process and the controls used to ensure the integrity and confidentiality of the Key Pair.

The Saudi National SSL CA shall reject a subscriber certificate request if the requested Public Key does not meet the requirements set forth in Sections 6.1.5 and 6.1.6 or if it has a known weak Private Key.

Cryptographic keying material used by the Saudi National Root CA and the Saudi National SSL CA to sign certificates, CRLs or status information shall be generated in FIPS 140 Level 3 validated cryptographic modules.

The Saudi National SSL CA does not provide subscriber key generation or key management services.
<a id="6-1-2-private-key-delivery-to-subscriber"></a>
### 6.1.2 Private Key Delivery to Subscriber


All Subscribers of the Saudi National SSL (including the Saudi National SSL CA and the Saudi National SSL Root CA itself) generate their own Key Pairs and therefore do not need Private Key delivery.

The Saudi National SSL Root CA and the Saudi National SSL CA do not deliver subscriber private keys.
<a id="6-1-3-public-key-delivery-to-certificate-issuer"></a>
### 6.1.3 Public Key Delivery to Certificate Issuer


Where the Subscriber or RA generates Key Pairs, the Public Key and the Subscriber’s identity shall be delivered securely to the Saudi National SSL for Certificate issuance. The delivery mechanism shall bind the Subscriber’s verified identity to the Public Key.

Applicant public keys are delivered for Certificate issuance using an industry-standard secure protocol. The Saudi National SSL Root CA and the Saudi National SSL CA only accept Public Keys from Subscribers delivered in a PKCS\#10 Certificate Signing Request (CSR) as part of the Certificate application process.

CA applicant public keys must be delivered for Certificate issuance using an industry-standard secure protocol and in a formal key generation ceremony. No end entity, subscriber Certificates are issued from the Saudi National SSL Root CA.

<a id="6-1-4-ca-public-key-delivery-to-relying-parties"></a>
### 6.1.4 CA Public Key Delivery to Relying Parties


The Saudi National SSL ensures that their Subscribers and Relying Parties receive and maintain the trust anchor in a trustworthy fashion in such a way as to prevent substitution attacks.

Saudi National SSL Root CA and the Saudi National SS CA Public Keys are publicly available at <http://ssl.gov.sa/repository>

The Saudi National SSL shall work with commercial browsers to embed its Root Certificate Public Keys into root stores.

<a id="6-1-5-key-sizes"></a>
### 6.1.5 Key Sizes

Key pairs shall be sufficient to prevent others from determining the key pair’s private key using cryptanalysis during the expected utilization of such key pairs. Key sizes are described in section 6.3.2. All FIPS-approved signature algorithms shall be considered acceptable. If the Saudi National SSL determines that the security of a particular algorithm may be compromised, it may propose a schedule for transition to the other stronger algorithms.

The following are algorithm types and key sizes for CAs and End Entity certificates in the Saudi National SSL:

**Root CA Certificate**
|         |     |
|-------------------------|------------|
| Digest algorithm        | SHA‐512    |
|-------------------------|------------|
| RSA modulus size (bits) | 4096 bits  |

**Issuing CA and End Entity Certificates**
|         |     |
|-------------------------|------------|
| Digest algorithm        | SHA-256    |
|-------------------------|------------|
| RSA modulus size (bits) | 3072 bits  |

<a id="6-1-6-public-key-parameters-generation-and-quality-checking"></a>
### 6.1.6 Public Key Parameters Generation and Quality Checking

The Saudi National SSL Root CA and the Saudi National SSL CA generates Key Pairs in accordance with Section 6.1.6 of the Baseline Requirements and uses reasonable techniques to validate the suitability of Public Keys presented by Subscribers. The quality of the generated Key Parameters is verified in accordance with Baseline Requirements.
Known weak keys and compromised keys are tested for and rejected at the point of submission.
<a id="6-1-7-key-usage-purposes-as-per-x509-v3-key-usage-field"></a>
### 6.1.7 Key Usage Purposes (as per X.509 v3 key usage field)

The use of a specific key shall be determined by the key usage and extended key usage extension in the X.509 Certificate.

For Saudi National SSL Root CA:

-   The Saudi National SSL Root CA sets key usage and extended key usage limitations of its Saudi National SSL CA Certificate via the X.509 v3 Key Usage and Extended Key Usage Fields.
-   Private Keys corresponding to Root Certificates are not used to sign Certificates except in the following cases:
	1.  Self-signed Certificates to represent the Root CA itself;
	2.  Certificates for Subordinate/Issuing CAs;
	3.  Certificates for CRL verification.
-   Key Usage or extended key usage for the Saudi National SSL Root CA Certificate and the Saudi National SSL CA Certificate are set as per the profiles defined in Appendix A of this CP and CPS.
-   Any other use not specified is prohibited.

For Saudi National SSL CA (Issuing CA):

-   The Saudi National SSL CA sets key usage and extended key usage of Subscriber Certificates via the key usage fields for X.509 v3 Certificates.
-   Subscribers and Relying Parties should only use Subscriber Certificates in compliance with the Saudi National SSL CP and CPS, and applicable laws.
-   The Saudi National SSL CA’s Private Keys may be used for Digital Certificate signing and CRL and OCSP response signing. Refer to the Saudi National SSL CA Certificate Profile in Appendix A of this CP and CPS.
-   Key Usage and Extended Key Usage parameters for the various Subscriber certificate types are defined in the Certificate Profiles in Appendix A of this CP and CPS.
-   Any other use not specified above is prohibited.
<a id="6-2-private-key-protection-and-cryptographic-module-engineering-controls"></a>
## 6.2 Private Key Protection and Cryptographic-Module Engineering Controls


The Saudi National SSL shall implement physical and logical safeguards to prevent unauthorized Certificate issuance.  Protection of the Saudi National SSL CA’s Private Key outside the validated system or device specified above must consist of physical security, encryption, or a combination of both, to prevent disclosure of the Private Key.  The Saudi National SSL shall encrypt its Private Key with an algorithm and key length that are capable of withstanding cryptanalytic attacks for the residual life of the encrypted key or key part.
<a id="6-2-1-cryptographic-module-standards-and-controls"></a>
### 6.2.1 Cryptographic Module Standards and Controls

Cryptographic modules employed in the Saudi National SSL comply with FIPS-PUB 140-2 “Security Requirements for Cryptographic Modules.”  The Hardware Security Modules (HSMs) used for key generation meet the requirements of FIPS 140-2 Level 3 to store the CA keys.  The Saudi National SSL Root and the Saudi National SSL CAs ensure that all systems signing Certificates and CRLs or generating OCSP responses use FIPS 140-2 level 3 as the minimum level of cryptographic protection.
The Saudi National SSL CAs Private Keys are kept in a physically secure location, and are never stored unencrypted outside of hardware security modules.
<a id="6-2-2-private-key-multi-person-control"></a>
### 6.2.2 Private Key Multi-Person Control

The Saudi National SSL Root CA and Saudi National SSL CA shall activate Private Keys for cryptographic operations with multi-person control, using people in trusted roles. The trusted roles that operate the multi-person controls are authenticated using token and PIN code.  Refer to the PKI Trusted Roles for more details.
The Saudi National SSL Root CA Saudi National SSL CA private signing keys requires multiple-person control. Multi-person control of the CA private key is achieved using an “m-of-n” split key knowledge scheme.  The CA keys can only be accessed physically and logically by adhering to '2 out of 4' control, meaning that 2 of the 4 persons are present.
The CA Private Key activation, use and backup operations shall require multi-person control as follows:

| CA                                 | \*Shareholder Control     | HSM Control                                                       |
|------------------------------------|---------------------------|-------------------------------------------------------------------|
| Saudi National SSL Root CA         | Three of five             | At least two trusted personnel must be present (two out of three) |
| Saudi National SSL CA (Issuing CA) | Three of five             | At least two trusted personnel must be present (two out of three) |

\*Shareholder of a CA key share
<a id="6-2-3-private-key-escrow"></a>
### 6.2.3 Private Key Escrow

The Saudi National SSL Root CA and the Saudi National SSL CA do not escrow CA private keys.
<a id="6-2-4-private-key-backup"></a>
### 6.2.4 Private Key Backup

The Saudi National SSL Root CA and Issuing CA private keys are backed up under the same multi-person control as the original CA private key which are generated and operated inside a cryptographic module, which has been evaluated to at least FIPS 140-2 Level 3. A single CA private key backup copy is stored at the primary CA location. A second CA private key backup copy is kept at the CA backup/disaster recovery location identified as the business continuity location.

Key Backups are created as part of the key generation ceremony procedure.
<a id="6-2-5-private-key-archival"></a>
### 6.2.5 Private Key Archival


The Saudi National SSL does not archive Private Keys.
<a id="6-2-6-private-key-transfer-into-or-from-a-cryptographic-module"></a>
### 6.2.6 Private Key Transfer into or from a Cryptographic Module


The cryptographic modules implemented by the Saudi National SSL which generate, activate, and store CA keys are validated to FIPS 140-2 Level 3, ensuring that the CA keys can only be output in encrypted form.

The CA private keys are generated, activated, and remain on the same hardware cryptographic module as part of a key ceremony.

The CA private keys are cloned for secure backup from the master hardware cryptographic module directly to the backup hardware cryptographic module(s) using secure mechanisms during a key ceremony.

The CA Private Keys are never existed in plain text outside of a cryptographic module.

The CA private keys are never temporarily or permanently saved in software for any purpose.

Other than for routine backup and restoration, the Saudi National SSL CA private keys migrated/transferred from one secure cryptographic device to another are completed in a physically secure environment by those in trusted roles under trusted, multi-person control.
<a id="6-2-7-private-key-storage-on-cryptographic-module"></a>
### 6.2.7 Private Key Storage on Cryptographic Module

The Saudi National SSL Root CA and the Saudi National SSL CA private keys are stored on FIPS 140-2 Level 3 cryptographic module in encrypted form.  Root CA Private Keys are stored offline on HSMs.  The Saudi National SSL CA private keys held on hardware cryptographic modules are stored in encrypted form.
<a id="6-2-8-method-of-activating-private-key"></a>
### 6.2.8 Method of Activating Private Key

The Saudi National Root CA and the Saudi National SSL CA private keys are activated by the trusted main stakeholders and authorized personnel, supplying their activation data. Such activation data are held on secure media and require completing an authentication process using a password or PIN.

The Saudi National SSL is responsible for activating the Private Keys of it CAs, during a key ceremony, in accordance with the instructions and documentation provided by the manufacturer of the Hardware Security Module.

Subscribers are solely responsible for protecting their Private Keys. Subscribers should use a strong password or equivalent authentication method. They should also take measures for the physical protection of their workstation to prevent the use of the workstation and its associated private key without the Subscriber’s authorization.
<a id="6-2-9-method-of-deactivating-private-key"></a>
### 6.2.9 Method of Deactivating Private Key


The CA PA must authorize any CA Private Key deactivation.

The main stakeholders and authorized personnel deactivate a CA’s private keys by removing their secure media, storing it in a secure container or environment when not in use, and deactivating it in accordance with applicable instructions specified by the cryptographic module manufacturer.
<a id="6-2-10-method-of-destroying-private-key"></a>
### 6.2.10 Method of Destroying Private Key


The Saudi National SSL CA Private Keys must be destroyed when they are no longer needed or when the Certificate to which they correspond have expired or are revoked. The Saudi National SSL CA PA must authorize any CA Private Key destruction. Destroying Private Keys requires the Saudi National SSL to destroy all associated CA secret activation data in the HSM in such a manner that no information can be used to deduce any part of the Private Key.

The Saudi National SSL Root CA and the Saudi National SSL CA private keys that no longer serve valid business purposes or copies of CA keys that are at the end of the key pair life cycle are destroyed.

The Saudi National SSL CA personnel will destroy the CA Private Key (including all associated CA secret activation data, as well as backups of Private Keys) by deleting and overwriting the key data via HSM re-initialization or zeroization, or physical destruction with a metal shredder or hammer. Such destruction is documented and witnessed.
<a id="6-2-11-cryptographic-module-rating"></a>
### 6.2.11 Cryptographic Module Rating

Cryptographic modules are certified to FIPS 140-2 level 3.  See Section 6.2.1.
For the offline Saudi National SSL Root CA, the cryptographic hardware is verified on a periodic basis. The hardware is verified by powering up the Root CA HSM and running diagnostics at least once per year.
<a id="6-3-other-aspects-of-key-pair-management"></a>
## 6.3 Other Aspects of Key Pair Management

<a id="6-3-1-public-key-archival"></a>
### 6.3.1 Public Key Archival

The Saudi National SSL archives Public Keys from Certificates.
<a id="6-3-2-certificate-operational-periods-and-key-pair-usage-periods"></a>
### 6.3.2 Certificate Operational Periods and Key Pair Usage Periods


The table below shows key usage, length, and Certificate lifetime:

| Key/Certificate                                                | Minimum Key Length in Bits     | Maximum Validity Period                                                |
|----------------------------------------------------------------|--------------------------------|------------------------------------------------------------------------|
| Saudi National SSL Root CA signing Key and Certificate         | 4096                           | 240 months or 20 years or valid not beyond 2043, whichever is earlier. |
| Saudi National SSL CA signing key and Certificate (Issuing CA) | 3072                           | 120 months or 10 years valid not beyond 2033, whichever is earlier.    |
| End Entity SSL Certificate                                     | 3072                           | 12 months                                                              |

The Saudi National SSL complies with the Baseline Requirements with respect to the maximum Validity Period.
<a id="6-4-activation-data"></a>
## 6.4 Activation Data

<a id="6-4-1-activation-data-generation-and-installation"></a>
### 6.4.1 Activation Data Generation and Installation


The Saudi National SSL Root CA and the Saudi National SSL CA activation data used to activate CA private keys shall be generated during a key ceremony, in conjunction with multi-person control, and shall have an appropriate level of strength for the keys or data to be protected.

The Saudi National SSL cryptographic module activation data will be generated locally at the time of key generation by personnel in the trusted role and responsible for controlling the activation data. Refer to Section 6.1.1 for the key generation ceremony details. Activation data is generated automatically by the appropriate HSM. It is then delivered to a holder of a share of the key, a person in a trusted role. The delivery method maintains the confidentiality and integrity of the activation data.

<a id="6-4-2-activation-data-protection"></a>
### 6.4.2 Activation Data Protection

The Saudi National SSL Root CA and the Saudi National SSL CA activation data is protected from disclosure through cryptographic and physical access control mechanisms. The CA activation data is stored on hardware tokens.
<a id="6-4-3-other-aspects-of-activation-data"></a>
### 6.4.3 Other Aspects of Activation Data

The Saudi National SSL Root CA and the Saudi National SSL CA activation data may only be held by personnel in trusted roles.
<a id="6-5-computer-security-controls"></a>
## 6.5 Computer Security Controls

<a id="6-5-1-specific-computer-security-technical-requirements"></a>
### 6.5.1 Specific Computer Security Technical Requirements


Computer security technical requirements are achieved by utilizing a combination of hardened system software configurations, operating system security features, malicious code protection on user workstations, firewalls, intrusion prevention systems on the network, and physical safeguards. The Saudi National SSL components must include the following functions:

-   Require authenticated logins for trusted roles.
-   Enforce multi‐factor authentication for all accounts capable of directly causing Certificate issuance.
-   Provide discretionary access control with the least privilege.
-   Provide security audit capability (protected in integrity).
-   Prohibit object re-use.
-   Require the use of a strong password policy.
-   Require the use of cryptography for session communication.
-   Require a trusted path for identification and authentication.
-   Provide means for malicious code protection.
-   Provide means to maintain software and firmware integrity
-   Provide domain isolation and partitioning for different systems and processes, and
-   Provide self-protection for the operating system.

The computer systems are configured with the minimum of the required accounts and network services enabled.
<a id="6-5-2-computer-security-rating"></a>
### 6.5.2 Computer Security Rating

No stipulation.
<a id="6-6-life-cycle-technical-controls"></a>
## 6.6 Life Cycle Technical Controls

<a id="6-6-1-system-development-controls"></a>
### 6.6.1 System Development Controls


The system development controls for the Saudi National SSL are as follows:

-   The system software is licensed from the vendor; no development or modification is done by the Saudi National SSL;
-   System software is released by the vendor with a crypto hash that can be used to verify the integrity of the software prior to installation. (This requirement does not apply to commercial off-the-shelf hardware or software);
-   Use software that has been designed and developed under a formal, documented development methodology;
-   Use Open source software only when meets the security requirements through software verification and validation and structure development management.
-   Hardware and software procured are purchased in a fashion to reduce the likelihood that any particular component was tampered with (e.g., by ensuring the equipment was randomly selected at time of purchase);
-   Hardware and software are developed in a controlled environment, and the development processes are defined and documented. This requirement does not apply to commercial off-the-shelf hardware or software;
-   The Saudi National SSL CA has a quality assurance process that is applied to all software updates and patches;
-   The Saudi National SSL CA system is implemented and tested in a non-production environment prior to implementation in a production environment;
-   No change is made to the production environment unless the change has gone through the Saudi National SSL PKI Change Management process;
-   All hardware must be shipped or delivered via controlled methods that provide a continuous chain of accountability, from the purchase location to the operations location;
-   The hardware and software are dedicated to performing CA activities. There are no other applications, hardware devices, network connections, or component software installed which are not part of the CA operation;
-   Proper care is taken to prevent malicious software from being loaded onto the equipment. Only applications required to perform the CA operations are installed on the equipment and are obtained from sources authorized by local policy. The Saudi National SSL hardware and software are scanned for malicious code on first use and periodically thereafter; and
-   Hardware and software updates are purchased or developed in the same manner as original equipment; and are installed by trusted and trained personnel in a defined manner.
<a id="6-6-2-security-management-controls"></a>
### 6.6.2 Security Management Controls


The Saudi National SSL maintains controls to provide reasonable assurance that changes to CA systems, operating systems, databases, applications, network devices, and hardware are documented, tested, authorized, and properly implemented to maintain CA system integrity.

The configuration of the Saudi National SSL CA systems and any modifications and upgrades are documented and controlled. There is a mechanism for detecting unauthorized modification to software or configuration. A formal configuration management methodology is used to install and maintain the system. No upgrades are permitted without prior offline testing and assessment, and regular backups are taken.  When first loaded, the Saudi National SSL CA software is checked as being supplied from the vendor, with no modifications, and is the version intended for use.
<a id="6-6-3-life-cycle-security-controls"></a>
### 6.6.3 Life Cycle Security Controls


The Saudi National SSL CA provides the security policies and processes to ensure a trustworthy, secure environment.
Only applications required to perform the CA operations are installed on the equipment and are obtained from trusted sources.
All software used is kept up to date according to vendor requirements.
Anti-virus software running on the workstations is automatically kept up to date.
<a id="6-7-network-security-controls"></a>
## 6.7 Network Security Controls


The Saudi National SSL CA certificate systems are protected by a set of controls that implement the CA/Browser Forum's Network and Certificate System Security Requirements that prevent unauthorized access, tampering and denial-of-service attacks.

These controls include, but are not limited to the following:

-   operating hardware firewalls for network perimeter control
-   continuously monitoring for system health and security events
-   performing regular vulnerability scans and applying system security patches in a timely manner
-   managing logical access permissions in accordance with a formal procedure
-   enforcing multi-factor authentication
-   monitoring the configuration of access permissions
-   regularly training all personnel acting in a Trusted Role

The Saudi National SSL use a network design of multiple security layers, using several security technologies, including Next-Generation firewalls with integrated intrusion prevention capabilities or features, to protect network access to online CA’s and Repository. These technologies limit the services allowed to and from the online CA’s and Repository to those authorized to have such access.

The Saudi National SSL network security controls protect the Saudi National SSL infrastructure against network attacks. All unused network ports and services are turned off. These network security controls include effective firewall management, port restrictions, and IP address filtering. The Saudi National SSL blocks all ports and protocols and opens only ports necessary to enable CA functions.

The Saudi National SSL Root CA is operated as an Offline CA and does not connect to any network.

Root Keys are kept offline and brought online only when necessary to sign Certificate-issuing subordinate CAs, OCSP Responder Certificates, or periodic CRLs. Firewalls are configured to allow access only by the addresses, ports, protocols, and commands required for the trustworthy provision of PKI services by such systems.

The Saudi National SSL documents and controls the configuration of its systems, including any upgrades or modifications made.

<a id="6-8-time-stamping"></a>
## 6.8 Time-stamping

All online Saudi National SSL CA components are regularly synchronized with a Network Time Protocol (NTP) service. A dedicated authority, such as a timestamping authority, may provide this trusted time.  Time derived from the time service shall be used for establishing the time of:
• Initial validity time of a CA Certificate;
• Revocation of a CA Certificate;
• Posting of CRL updates; and
• Issuance of Subscriber end entity Certificates.

For offline Saudi National Root CA, refer to section 5.5.5

Electronic or manual procedures may be used to maintain system time. Clock adjustments are auditable events.

<a id="7-certificate-crl-and-ocsp-profiles"></a>
# 7. Certificate, CRL, and OCSP Profiles

<a id="7-1-certificate-profile"></a>
## 7.1 Certificate Profile


This section contains the rules and guidelines followed by this CA in populating X.509 certificates and CRL extensions. The Certificate profile for the Saudi National SSL Root CA and the Saudi National SSL CA is described in this section.

The Saudi National SSL Certificates conform to RFC 5280, Internet X.509 Public Key Infrastructure Certificate and CRL Profile. Certificate extensions and their criticality, as well as cryptographic algorithm object identifiers, are populated according to the IETF RFC 5280 standard. Moreover, the Saudi National SSL meets the technical requirements set forth in Section 2.2, Section 6.1.5, and Section 6.1.6 of this document.

The Saudi National SSL CA generates a unique non‐sequential Subscriber Certificate serial numbers greater than zero (0) containing at least 64 bits of output from a CSPRNG. As an exception to RFC5280, a precertificate and certificate share the same serial number.

Where stipulations of RFC 5280 are in conflict with applicable requirements of the CA/Browser Forum, the CA/Browser Form Baseline Requirements are followed.

Certificate profiles are covered in Appendix A of this CP and CPS.
<a id="7-1-1-version-numbers"></a>
### 7.1.1 Version Numbers

The Saudi National SSL issues X.509 v3 Certificates.
<a id="7-1-2-certificate-extensions"></a>
### 7.1.2 Certificate Extensions


The Saudi National SSL issues Certificates in compliance with RFC 5280 and meets the requirements for Certificate content and extensions as specified in the Baseline Requirements. Refer to the Certificate Extensions in Appendix A of this CP and CPS for Saudi National SSL Root CA, the Saudi National SSL CA and Subscriber Certificates.

**Precertificate Profile**

A precertificate is a signed data structure that can be submitted to a Certificate Transparency log, as defined by RFC 6962. A precertificate appears structurally identical to a certificate, with the exception of a special critical poison extension in the extensions field, (OID: 1.3.6.1.4.1.11129.2.4.3). This extension ensures that the Precertificate will not be accepted as a certificate by clients conforming to RFC 5280. The existence of a signed precertificate can be treated as evidence of a corresponding certificate also existing, as the signature represents a binding commitment by the CA that it may issue such a certificate.

A precertificate is created after the Saudi National SSL CA has decided to issue a certificate, but prior to the actual signing of the Certificate. The precertificate is constructed and signed and corresponds to the certificate for purposes of submitting to Certificate Transparency Logs.

All other fields and extensions must be set in accordance with RFC 5280.
<a id="7-1-3-algorithm-object-identifiers"></a>
### 7.1.3 Algorithm Object Identifiers


For the Saudi National SSL Root CA, the following algorithm and its identifier are used:

sha512WithRSAEncryption algorithm (1.2.840.113549.1.1.13)

For the Saudi National SSL CA and end entity, subscriber certificates, the following algorithms and their identifiers are used:

sha256WithRSAEncryption algorithm (1.2.840.113549.1.1.11).

The algorithm identifier of the subject Public Key shall be rsaEncryption for the Saudi National SSL Root CA, the Saudi National SSL CA and end entity, subscriber certificates.

(OID: = 1.2.840.113549.1.1.1).

When RSA keys are encoded in a SubjectPublicKeyInfo structure, the algorithm field must consist of a rsaEncryption OID (1.2.840.113549.1.1.1) with a NULL parameter, as specified by RFC 8017, Appendix A.1 and RFC 3279, Section 2.3.1.

The encoded AlgorithmIdentifier for an RSA key must match the following hex-encoded bytes: 300d06092a864886f70d0101010500.

The Saudi National SSL does not use the id-RSASSA-PSS OID (1.2.840.113549.1.1.10) within a SubjectPublicKeyInfo to represent an RSA key.

The Saudi National SSL does not issue any Subscriber certificates or CA certificates using the SHA-1 algorithm.
<a id="7-1-4-name-forms"></a>
### 7.1.4 Name Forms


The Saudi National SSL shall issue Certificates with name forms compliant to RFC 5280 and section 7.1.4 of the Baseline Requirements.

For Saudi National SSL Root CA, name chaining of a Certificate is performed by matching the content of the Certificate Issuer Distinguished Name field of the Saudi National SSL CA Certificate to the Subject Distinguished Name of the Saudi National SSL Root CA that issued the Certificate.

For Saudi National SSL CA, name chaining of a Certificate is performed by matching the content of the Certificate Issuer Distinguished Name field of the Subscriber Certificate to the Subject Distinguished Name of the Saudi National SSL CA that issued the Certificate

For subscriber certificates, the Saudi National SSL maintains controls to provide reasonable assurance that it shall not issue certificates containing a Reserved IP Address or Internal Name in the subjectAltName extension or subject:commonName field.

The Saudi National SSL maintains controls to provide reasonable assurance that dNSNames in the subjectAltName extension shall not contain underscore characters.

The Saudi National SSL maintains controls to provide reasonable assurance that Subject information of Certificates shall conform to the Baseline Requirements, including:

-   subject:commonName
-   subject:organizationName
-   subject:givenName
-   subject:surname
-   subject:streetAddress
-   subject:localityName
-   subject:stateOrProvinceName
-   subject:postalCode
-   subject:countryName
-   subject:organizationalUnitName
-   Other Subject Attributes
-   Subject field requirements if Reserved Certificate Policy Identifiers are asserted
-   Subject Information for Root and Subordinate CA certificates

Wildcard SSL Certificates include a wildcard asterisk as first character in the CN or SAN. The position of the asterisk as first label of “public suffixes” (e.g., “\*.com”, “\*.gov.sa”) is validated by the Saudi National SSL CA and lead to rejection of the wildcard certificate request.

Certificates issued by the Saudi National SSL contain the full X.500 distinguished name of the Certificate issuer and Certificate subject in the issuer name and subject name fields. Distinguished names are in the form of an X.501 printable string.

Refer to Appendix A of this CP and CPS.
<a id="7-1-5-name-constraints"></a>
### 7.1.5 Name Constraints

The Saudi National SSL does not currently operate technically constrained Subordinate CAs.
The Saudi National SSL Root CA may issue Certificates with name constraints where necessary and mark them as critical where necessary.
The Saudi National SSL CA is not considered technically constrained.
<a id="7-1-6-certificate-policy-object-identifier"></a>
### 7.1.6 Certificate Policy Object Identifier

The Saudi National SSL CP and CPS policy object identifiers (OID) are as stated in Section 1.2.
The Saudi National SSL Root CA Certificate does not contain the CertificatePolicies extension.
The Saudi National SSL CA (Issuing CA) is an Affiliate of its issuer, the Saudi National SSL Root CA, and asserts the “anyPolicy” identifier 2.5.29.32.0 to indicate the Certificate is issued and managed in compliance with the Requirements.
The Saudi National SSL CA issues certificates to Subscribers that comply with the latest version of the CA/Browser Forum Baseline Requirements.
For the Saudi National SSL CA includes the following CA/Browser Forum reserved certificate policy identifiers in its Certificates’ certificatePolicies extension to assert compliance with the Requirements:
- OID 2.23.140.1.2.2 is included in Organization-Validation certificates to assert domain and organization validated in accordance with the Requirements.
<a id="7-1-7-usage-of-policy-constraints-extension"></a>
### 7.1.7 Usage of Policy Constraints Extension

No stipulation.
<a id="7-1-8-policy-qualifiers-syntax-and-semantics"></a>
### 7.1.8 Policy Qualifiers Syntax and Semantics

No stipulation.
<a id="7-1-9-processing-semantics-for-the-critical-certificate-policies-extension"></a>
### 7.1.9 Processing Semantics for the Critical Certificate Policies Extension

No stipulation.
<a id="7-2-crl-profile"></a>
## 7.2 CRL Profile


Based on the revocation request reason, Saudi National SSL will determine whether this relates to a CRLReason code stated below. When the revocation request reason cannot be linked to one of the following reasons, then the reasonCode extension will not be provided:

-   keyCompromise (RFC 5280 CRLReason \#1);
-   privilegeWithdrawn (RFC 5280 CRLReason \#9);
-   cessationOfOperation (RFC 5280 CRLReason \#5);
-   affiliationChanged (RFC 5280 CRLReason \#3); or
-   superseded (RFC 5280 CRLReason \#4).

If the reason for revocation was not provided by the Subscriber, then “unspecified (0)” may be used for the CRLReason.

<a id="7-2-1-version-numbers"></a>
### 7.2.1 Version Numbers

The Saudi National SSL issues X.509 version two (v2) CRLs in compliance with RFC 5280. Refer to Appendix A of this CP and CPS.
<a id="7-2-2-crl-and-crl-entry-extensions"></a>
### 7.2.2 CRL and CRL Entry Extensions


CRLs have the following extensions:

<table>
<tbody>
<tr>
<td>CRL Number: </td>
<td>Monotonically increasing serial number for each CRL</td>
</tr>
<tr>
<td>Authority Key Identifier:  </td>
<td> AKI of the issuing CA for chaining/validation requirements</td>
</tr>
<tr>
<td>Reason Code:  </td>
<td> Specify reason for revocation in list of reason codes in section 7.2, if included</td>
</tr>
</tbody>
</table>


| CRL Number:                   | Monotonically increasing serial number for each CRL                               |
| Authority Key Identifier:     | AKI of the issuing CA for chaining/validation requirements                        |
| Reason Code:                  | Specify reason for revocation in list of reason codes in section 7.2, if included |

When possible, the Saudi National SSL must use Delta CRLs.
<a id="7-3-ocsp-profile"></a>
## 7.3 OCSP Profile

The Saudi National SSL operates an Online Certificate Status Profile (OCSP) responder in compliance with RFC 6960 and highlights this within the AIA extension via an OCSP responder URL. Refer to Appendix A of this CP and CPS.
If a Root CA or Subordinate CA Certificate, including Cross‐Certified Subordinate CA Certificates, and that certificate has been revoked, then the revocationReason field within the RevokedInfo of the CertStatus is present and asserted. The CRLReason indicated contains a value permitted for CRLs, as specified in section 7.2.2
<a id="7-3-1-version-numbers"></a>
### 7.3.1 Version Numbers

The Saudi National SSL CA issues v1 responses.
<a id="7-3-2-ocsp-extensions"></a>
### 7.3.2 OCSP Extensions

The following OCSP Extensions apply for the Saudi National SSL CA:

| Extension Standards             | OID                  | Value                       |
|---------------------------------|----------------------|-----------------------------|
| Authority Key Identifier        | 2.5.29.35            |                             |
| Key Identifier                  |                      | 160-bit SHA-1 hash (Key ID) |
| OCSP No Revocation Checking     | 1.3.6.1.5.5.7.48.1.5 | 05 00                       |
| Basic Constraints               | 2.5.29.19            |                             |
| CA                              |                      | FALSE                       |
| Subject Key Identifier          | 2.5.29.14            |                             |
| Key Identifier                  |                      | 160-bit SHA-1 hash (Key ID) |
| Key Usage                       | 2.5.29.15            |                             |
| Digital Signature               |                      |                             |
| Extended Key Usage              | 2.5.29.37            |                             |
| OCSP Signer                     |                      |                             |

The singleExtensions of an OCSP response shall not contain the *reasonCode* (OID 2.5.29.21) CRL entry extension.

<a id="8-compliance-audit-and-other-assessments"></a>
# 8. Compliance Audit and Other Assessments

The CA PA oversees compliance with the Saudi National SSL. The CA PA shall ensure that the requirements of the Saudi National SSL CP and CPS, the SSL PKI Operations Policies and Procedures shall be implemented and enforced.

The Saudi National SSL, at all times:

1.  Complies with the Baseline Requirements as published on <https://cabforum.org/>;
2.  Complies with the audit requirements outlined in this section and
3.  Be licensed as a CA in each jurisdiction where it operates if licensing is required by the law of such jurisdiction to issue Certificates.

The Saudi National SSL has a compliance audit mechanism in place to ensure that the requirements of the and CP and CPS have been implemented and enforced. CAs are audited for compliance with the currently applicable version of one or more of the following standards:

-   WebTrust for Certification Authorities
-   WebTrust Principles and Criteria for Certification Authorities – SSL Baseline with Network Security.

<a id="8-1-frequency-or-circumstances-of-assessments"></a>
## 8.1 Frequency or Circumstances of Assessments

The Saudi National SSL CA is subjected to periodic compliance audits, which are no less frequent than once a year, after each significant change to the deployed procedures and techniques and must be performed by a Qualified Auditor. The Saudi National SSL also performs internal audits at least every quarter against a randomly selected sample for monitoring adherence and service quality. Moreover, the Saudi National SSL may require ad-hoc compliance audits of the Saudi National SSL PKI environment to validate that it is operating in accordance with the respective CP and CPS, and other supporting SSL PKI Operations Policies and Procedures.
The Saudi National SSL completes a compliance audit to ensure compliance with the WebTrust standards via a Qualified Auditor on at least an annual basis.
<a id="8-2-identity-and-qualifications-of-assessor"></a>
## 8.2 Identity and Qualifications of Assessor

A Qualified Auditor performs the audit under the Saudi National SSL. A Qualified Auditor means a natural person, Legal Entity, or group of natural persons or Legal Entities that collectively possess the following qualifications and skills:
- Independence from the subject of the audit;
- The ability to conduct an audit that addresses the criteria specified in an Eligible Audit Scheme; refer to Section 8.4, Baseline Requirements
- Employs individuals who have proficiency in examining Public Key Infrastructure technology, information security tools and techniques, information technology, security auditing, and the third-party attestation function;
- Certified, accredited, licensed (i.e., licensed WebTrust auditor), or otherwise assessed as meeting the qualification requirements of auditors under the audit scheme; and
- Bound by law, government regulation, or professional code of ethics.

The CA PA appoints a Qualified Auditor, a Licensed WebTrust Practitioner, to perform such compliance audits as a primary responsibility.
<a id="8-3-assessors-relationship-to-assessed-entity"></a>
## 8.3 Assessor’s Relationship to Assessed Entity

To provide an unbiased and independent evaluation, the auditor and audited party do not have any current or planned financial, legal, or other relationship that could result in a conflict of interest.  The Saudi National SSL selects auditors/assessors completely independent from the Saudi National SSL.
<a id="8-4-topics-covered-by-assessment"></a>
## 8.4 Topics Covered By Assessment

The compliance audits will verify whether the Saudi National SSL PKI operations environment complies with the Saudi National SSL CP and CPS, and supporting SSL PKI Operations Policies and Procedures. The term SSL PKI CA operations environment defines the total environment and includes, but not limited to:

-   All documentation and records;
-   Contracts and agreements;
-   Compliance with Applicable Law;
-   Physical and logical controls;
-   Personnel and approved roles/tasks;
-   Hardware (e.g., servers, desktops, hardware security modules, network devices, and security devices), and
-   Software and information.

    The Saudi National SSL shall undergo an audit in accordance with the following latest, applicable schemes:

-   WebTrust for Certification Authorities
-   WebTrust Principles and Criteria for Certification Authorities – SSL Baseline with Network Security
-   CA/Browser Forum Baseline Requirements
<a id="8-5-actions-taken-as-a-result-of-deficiency"></a>
## 8.5 Actions Taken As A Result of Deficiency


If the auditor finds irregularities, the Saudi National SSL will be informed in writing of the findings immediately. The Saudi National SSL must submit a report to the auditor or directly to the CA PA regarding any remedial action the Saudi National SSL will take in response to the identified deficiencies. This report will include a time for completion to be approved by the auditor or the CA PA as appropriate.

If required by the applicable supervisory authority or accrediting body, the material non-compliance and corrective action will be reported to the relevant body.
<a id="8-6-communication-of-results"></a>
## 8.6 Communication of Results

Audit results are reported to the CA PA for analysis and resolution of any deficiency through a subsequent corrective action plan.

Where required, the results of audits on the Saudi National SSL CAs are communicated to the relevant standards bodies (i.e., WebTrust).

A copy of the latest Saudi National SSL WebTrust for CA audit report can be found at: <https://ssl.gov.sa/repository>.
<a id="8-7-self-audits"></a>
## 8.7 Self-Audits

During the period in which the Saudi National SSL issues Certificates, the Saudi National SSL shall monitor adherence to its CP and CPS, and the Baseline Requirements published on [https://cabforum.org](https://cabforum.org) and strictly control its service quality by performing self-audits on at least a quarterly basis against a randomly selected sample of the greater of one Certificate or at least three percent of the Certificates issued by it during the period commencing immediately after the previous self‐audit sample was taken. Refer to the SSL OKI Audit and Compliance Policy for more details.
<a id="9-other-business-and-legal-matters"></a>
# 9. Other Business and Legal Matters

<a id="9-1-fees"></a>
## 9.1 Fees

The Saudi National SSL may charge fees for Certificate issuance, renewal, re-issuance or re-key. Fees and any associated terms and conditions should be communicated clearly to Applicants.
<a id="9-1-1-certificate-issuance-or-renewal-fee"></a>
### 9.1.1 Certificate Issuance or Renewal Fee

The Saudi National SSL may charge fees for Certificate issuance and renewal. Fees and any associated terms and conditions should be communicated clearly to Applicants.
<a id="9-1-2-certificate-access-fees"></a>
### 9.1.2 Certificate Access Fees

The Saudi National SSL may charge fees for access to any database which stores issued Certificates.
<a id="9-1-3-revocation-or-status-information-access-fee"></a>
### 9.1.3 Revocation or Status Information Access Fee

No fee is charged for digital Certificate revocation or status information access.
<a id="9-1-4-fees-for-other-services"></a>
### 9.1.4 Fees for Other Services

The Saudi National SSL does not charge for other services.
<a id="9-1-5-refund-policy"></a>
### 9.1.5 Refund Policy

The Saudi National SSL may offer refunds to Subscribers. Subscribers wishing to invoke a refund should have all issued Certificates revoked.
<a id="9-2-financial-responsibility"></a>
## 9.2 Financial Responsibility

The Saudi National SSL disclaims all liability, implicit or explicit, due to the use of any Certificates issued by the Saudi National SSL which certify public keys of CAs.
<a id="9-2-1-insurance-coverage"></a>
### 9.2.1 Insurance Coverage

No stipulation.
<a id="9-2-2-other-assets"></a>
### 9.2.2 Other Assets

No stipulation.
<a id="9-2-3-insurance-or-warranty-coverage-for-end-entities"></a>
### 9.2.3 Insurance or warranty Coverage for End-Entities

No stipulation.
It is the sole responsibility of subscribers and relying parties to ensure adequate insurance to cover risks using the Certificate or rendering respective services.
<a id="9-3-confidentiality-of-business-information"></a>
## 9.3 Confidentiality of Business Information

Information about the Saudi National SSL and not requiring protection may be made publicly available at the discretion of the Saudi National SSL or CA PA. Specific confidentiality requirements for business information are defined in applicable Agreements.
<a id="9-3-1-scope-of-confidential-information"></a>
### 9.3.1 Scope of Confidential Information

Any corporate or personal information held by the Saudi National SSL, CAs, or RAs related to the application and issuance of Certificates is considered confidential and will not be released without the prior consent of the relevant holder unless required otherwise by law or to fulfil the requirements of this CP and CPS, and in accordance with applicable agreements. Information contained in Certificates and related Certificate status is not confidential.
<a id="9-3-2-information-not-within-the-scope-of-confidential-information"></a>
### 9.3.2 Information not within the Scope of Confidential Information

Such information not within the scope of confidential information will be as specified by SSL PKI Operations Policies and Procedures and applicable Agreements.
<a id="9-3-3-responsibility-to-protect-confidential-information"></a>
### 9.3.3 Responsibility to Protect Confidential Information

All Saudi National SSL participants shall be responsible for protecting the confidential information they possess in accordance with applicable laws and agreements. The Saudi National SSL protect confidential information through its information security polices, standards and processes and through training and contracts with employees and contractors.
<a id="9-4-privacy-of-personal-information"></a>
## 9.4 Privacy of Personal Information

Any personal identifying information collected by the Saudi National SSL will be protected in accordance with the applicable agreements found within the repository. The Saudi National SSL will use reasonable measures to protect personal identifying information from disclosure to any third-party.
<a id="9-4-1-privacy-plan"></a>
### 9.4.1 Privacy Plan

All Subscribers identifying information, as defined by applicable agreements found within the repository, shall be protected from unauthorized disclosure.
<a id="9-4-2-information-treated-as-private"></a>
### 9.4.2 Information treated as Private

The applicable agreements on the repository define information to be treated as private. Any information about Subscribers not publicly available through the content of the issued Certificate, repository, and online CRLs is treated as private.
<a id="9-4-3-information-not-deemed-private"></a>
### 9.4.3 Information not deemed Private

Applicable agreements on the repository identify the personally identifiable information that can be collected to enable Certificate issuance. Information in Subscriber Certificates, such as the name, organization affiliation, and pubic key, will not be deemed private.
<a id="9-4-4-responsibility-to-protect-private-information"></a>
### 9.4.4 Responsibility to Protect Private Information

Any sensitive information shall be explicitly identified in the Agreement with the contracting party.
Access to this information shall be restricted to those with an official need-to-know to perform their official duties.
All information collected during the identity-proofing process shall be protected to ensure confidentiality and integrity.
<a id="9-4-5-notice-and-consent-to-use-private-information"></a>
### 9.4.5 Notice and Consent to Use Private Information

Requirements for notice and consent to use private information are defined in the respective Agreements.  Unless otherwise stated in this CP and CPS or by agreement, private information will not be used without the consent of the party to whom that information applies.
<a id="9-4-6-disclosure-pursuant-to-judicial-or-administrative-process"></a>
### 9.4.6 Disclosure Pursuant to Judicial or Administrative Process

Any disclosure shall be handled in accordance with the applicable agreements found on the repository.
<a id="9-4-7-other-information-disclosure-circumstances"></a>
### 9.4.7 Other Information Disclosure Circumstances

Any disclosure is handled in accordance with the applicable agreements found on the repository.
<a id="9-5-intellectual-property-rights"></a>
## 9.5 Intellectual Property Rights

The Saudi National SSL retains exclusive rights to any products or information developed under or pursuant to this CP and CPS.  The applicable agreements govern the allocation of Intellectual Property Rights among the Saudi National SSL participants.
<a id="9-6-representations-and-warranties"></a>
## 9.6 Representations and Warranties

<a id="9-6-1-ca-representations-and-warranties"></a>
### 9.6.1 CA Representations and Warranties

By issuing a Certificate, the Saudi National SSL makes the Certificate warranties listed herein to the following Subscribers and Relying Parties:
1.  The Subscriber that is a party to the Subscriber Agreement or Terms of Use for the Certificate;
2.  All Relying Parties who reasonably rely on a Valid Certificate. The Saudi National SSL represents and warrants to the Subscribers and Relying Parties that, when the Certificate is valid, it has complied with these Requirements and its CP and/or CPS in issuing and managing the Certificate.

The Certificate Warranties specifically include, but are not limited to, the following:
1.  **Right to Use Domain Name or IP Address**: At the time of issuance, the Saudi National SSL
i.  implemented a procedure for verifying that the Applicant either had the right to use, or had control of, the Domain Name(s) and IP address(es) listed in the Certificate’s subject field and subjectAltName extension (or, only in the case of Domain Names, was delegated such right or control by someone who had such right to use or control);
ii. followed the procedure when issuing the Certificate; and
iii.  accurately described the procedure in the Saudi National SSL’s CP and CPS;
2.  **Authorization for Certificate**: At the time of issuance, the Saudi National SSL 
i.  implemented a procedure for verifying that the Subject authorized the issuance of the Certificate and that the Applicant Representative is authorized to request the Certificate on behalf of the Subject;
ii. followed the procedure when issuing the Certificate; and
iii.  accurately described the procedure in the Saudi National SSL’s CP and CPS;
3.  **Accuracy of Information**: At the time of issuance, the Saudi National SSL
i.  implemented a procedure for verifying the accuracy of all of the information contained in the Certificate;
ii. followed the procedure when issuing the Certificate; and
iii.  accurately described the procedure in the the Saudi National SSL’s CP and CPS;
4.  **Identity of Applicant**: That if the Certificate contains Subject Identity Information, the Saudi National SSL 
i.  implemented a procedure to verify the identity of the Applicant in accordance with Section 3.2 and Section 7.1.2 of the Baseline Requirements; ii. followed the procedure when issuing the Certificate; and
iii. accurately described the procedure in the Saudi National SSL’s CP and CPS;
5.  **Subscriber Agreement**: That, if the Saudi National SSL and Subscriber are not Affiliated, the Subscriber and CA are parties to a legally valid and enforceable Subscriber Agreement that satisfies these Requirements, or, if the Saudi National SSL and Subscriber are the same entity or are Affiliated, the Applicant Representative acknowledged the Terms of Use;
6.  **Status**: The Saudi National SSL maintains a 24 x 7 publicly‐accessible Repository with current information regarding the status (valid or revoked) of all unexpired Certificates; and
7.  **Revocation**: The Saudi National SSL will revoke the Certificate for any reason specified in these Requirements.
The Saudi National SSL Root CA shall be responsible for the performance and warranties of the Saudi National SSL CA, for the Issuing CA’s compliance with these Requirements, and for all liabilities and indemnification obligations of the Subordinate CA under these Requirements, as if the Root CA were the Subordinate CA issuing the Certificates.

<a id="9-6-2-ra-representations-and-warranties"></a>
### 9.6.2 RA Representations and Warranties

An RA who performs registration functions represents and warrants that it shall comply with the stipulations of this CP and CPS.
<a id="9-6-3-subscriber-representations-and-warranties"></a>
### 9.6.3 Subscriber Representations and Warranties

1. A Subscriber is obligated to:
	- Secure the private key and take reasonable and necessary precautions to prevent loss, disclosure, modification, or unauthorized use. This includes password, or other activation data that is used to control access to the Subscriber’s private key;
	- Subscriber will provide accurate and complete information at all times to the Saudi National SSL CA, both in the Certificate Request and as otherwise requested by the Saudi National SSL in connection with issuance of a Certificate;
	- Subscriber shall review and verify the Certificate contents for accuracy;
	- Subscriber shall install an SSL Certificate only on servers that are accessible at the subjectAltName(s) listed in the Certificate, and use the Certificate solely in compliance with all applicable laws and solely in accordance with the Subscriber Agreement
	- Notify the Saudi National SSL in the event of a key compromise immediately whenever the Subscriber has reason to believe that the Subscriber’s private key has been lost, accessed by another individual, or compromised in any other manner;
	- Use the Subscriber Certificate that does not violate applicable laws in the Kingdom of Saudi Arabia;
	- Applicant acknowledges and accepts that Issuing CA is entitled to revoke the Certificate immediately if the Applicant violates the terms of the Subscriber Agreement or Terms of Use or if Issuing CA discovers that the Certificate is being used to enable criminal activities such as phishing attacks, fraud, or the distribution of malware; and
	- Immediately cease use of the Subscriber Certificate upon termination of the Subscriber Agreement, revocation, or expiration of the Subscriber Certificate.

2. Subscriber agrees that any use of the Subscriber Certificate to sign or otherwise approve the contents of any electronic record or message is attributable to Subscriber.  Subscriber agrees to be legally bound by the contents of any such electronic record or message.

<a id="9-6-4-relying-parties-representations-and-warranties"></a>
### 9.6.4 Relying Parties Representations and Warranties

A party relying on the Saudi National SSL CA’s Certificate warrants to:
- Have the technical capability to use Certificates;
- Receive notice of the Issuing CA and associated conditions for Relying Parties;
- Validate an Issuing CA’s Certificate by using Certificate status information (e.g. a CRL or OCSP) published by the issuing CA in accordance with the proper Certificate path validation procedure;
- Trust the Saudi National SSL CA Certificate only if all information featured on such Certificate can be verified via such a validation procedure as being correct and up to date;
- Rely on an Issuing CA’s Certificate, only as it may be reasonable under the circumstances; and
- Notify the appropriate RA immediately, if the Relying Party becomes aware of or suspects that a Private Key has been Compromised. 

The obligations of the Relying Party, if it is to reasonably rely on a Certificate, are to: 
- Verify the validity or revocation of the CA Certificate using current revocation status information as indicated to the Relying Party;
- Take account of any limitations on the usage of the Certificate indicated to the Relying Party either in the Certificate or this CP;
- Take any other precautions prescribed in the Saudi National SSL CA’s Certificate as well as any other policies or terms and conditions made available in the application context a Certificate might be used.

Relying Parties must at all times establish that it is reasonable to rely on a Certificate under the circumstances taking into account circumstances such as the specific application context a Certificate is used in.

<a id="9-6-5-representations-and-warranties-of-other-participants"></a>
### 9.6.5 Representations and Warranties Of Other Participants

No stipulation.
<a id="9-7-disclaimers-of-warranties"></a>
## 9.7 Disclaimers of Warranties

The Saudi National SSL, through its associated components, seeks to provide digital certification services according to international standards and best practices, using the most secure physical and electronic installations.

The Saudi National SSL provides no warranty, express or implied, statutory or otherwise, and disclaims any and all liability for the success or failure of the deployment of the Saudi National SSL or the legal validity, acceptance, or any other type of recognition of its Certificates, those issued by it or by other Subordinate entity, any digital signature backed by such Certificates, and any products provided by the Saudi National SSL. The Saudi National SSL disclaims any merchantability or fitness warranty for Certificates for a particular purpose.
<a id="9-8-limitations-of-liability"></a>
## 9.8 Limitations of Liability

Limitations on Liability:
- The Saudi National SSL will not incur any liability to Subscribers or any person to the extent that such liability results from their negligence, fraud, or willful misconduct;
- The Saudi National SSL assumes no liability whatsoever in relation to the use of Certificates or associated Public-Key/Private-Key pairs issued under this policy for any use other than in accordance with this policy.
- The Saudi National SSL will not be liable to any party whosoever for any damages suffered, whether directly or indirectly, as a result of an uncontrollable disruption of its services;
- End-Users are liable for any form of misrepresentation of information contained in the Certificate to relying parties even though the Saudi National SSL has accepted the information;
- Subscribers to compensate a Relying Party which incurs a loss as a result of the Subscriber’s breach of Subscriber agreement;
- Relying Parties shall bear the consequences of their failure to perform the Relying Party obligations;
- The Saudi National SSL denies any financial responsibility for damages or impairments from its CA operation.
<a id="9-9-indemnities"></a>
## 9.9 Indemnities


Notwithstanding any limitations on its liability to Subscribers and Relying Parties, the Saudi National SSL understands and acknowledges that the Application Software Suppliers who have a Root Certificate distribution agreement in place with the Root CA do not assume any obligation or potential liability of the Saudi National SSL under these requirements or that otherwise might exist because of the issuance or maintenance of Certificates or reliance thereon by Relying Parties or others.

Thus, except in the case where the Saudi National SSL is a government entity, the Saudi National SSL shall defend, indemnify, and hold harmless each Application Software Supplier for any and all claims, damages, and losses suffered by such Application Software Supplier related to a Certificate issued by the Saudi National SSL, regardless of the cause of action or legal theory involved. This does not apply, however, to any claim, damages, or loss suffered by such Application Software Supplier related to a Certificate issued by the Saudi National SSL where such claim, damage, or loss was directly caused by such Application Software Supplier’s software displaying as not trustworthy a Certificate that is still valid, or displaying as trustworthy: (1) a Certificate that has expired, or (2) a Certificate that has been revoked (but only in cases where the revocation status is currently available from the Saudi National SSL online, and the application software either failed to check such status or ignored an indication of revoked status).
<a id="9-10-term-and-termination"></a>
## 9.10 Term and Termination

<a id="9-10-1-term"></a>
### 9.10.1 Term

The CP and CPS becomes effective upon publication in the repository. Amendments to this CP AND CPS become effective upon publication of the approved version in the repository.
<a id="9-10-2-termination"></a>
### 9.10.2 Termination

As amended occasionally, this CP and CPS shall remain in force until a new version replaces it. The latest version of the Saudi National SSL CP and CPS can be found at: <https://ssl.gov.sa/repository>.
<a id="9-10-3-effect-of-termination-and-survival"></a>
### 9.10.3 Effect of Termination and Survival

Upon termination of this CP and CPS, participants are bound by its terms for all Certificates issued for the remainder of the validity periods of such Certificates.
<a id="9-11-individual-notices-and-communications-with-participants"></a>
## 9.11 Individual Notices and Communications with Participants

All communication between the Saudi National SSL, CA PA, the Saudi National SSL participants, shall be in writing or via email communication. The communication shall be signed on the appropriate organization letterhead if in writing. Electronic communication will be effective if received by the intended recipient.
<a id="9-12-amendments"></a>
## 9.12 Amendments

<a id="9-12-1-procedure-for-amendment"></a>
### 9.12.1 Procedure for Amendment

The CA PA reviews this CP and CPS at least once per year. Errors, updates, or suggested changes to this CP and CPS is communicated to the CA PA.  Such communication includes a description of the change, a change justification, and contact information for the person requesting the change. Any technical changes in the Saudi National SSL is managed as per the SSL PKI Change Management Policy.  The Saudi National SSL will incorporate any such change into a new version of this CP and CPS and, upon approval, publish the new version. The new CP and CPS will carry a new version number.
<a id="9-12-2-notification-mechanism-and-period"></a>
### 9.12.2 Notification Mechanism and Period

This CP and CPS and any subsequent updated versions are made available to the Saudi National SSL participants within ten business days from approval.

The Saudi National SSL reserves the right to amend this CP and CPS without notification for amendments that are not material, including without limitation corrections of typographical errors, changes to URLs, and changes to contact information. All Saudi National SSL CA participants and other parties designated by the Saudi National SSL CA can provide their comments to the Saudi National SSL.

The updated CP and CPS is published in the Saudi National SSL Repository at <http://ssl.gov.sa/repository>
<a id="9-12-3-circumstances-under-which-oid-must-be-changed"></a>
### 9.12.3 Circumstances under which OID must be Changed

The policy OID only changes if the change in the CP and CPS results in a material change to the trust by the relying parties, as determined by the Saudi National SSL, in its sole discretion.

The CA PA has the sole authority to determine whether an amendment to the CP and CPS requires an OID change.
<a id="9-13-dispute-resolution-provisions"></a>
## 9.13 Dispute Resolution Provisions

The use of Certificates issued by the Saudi National SSL is governed by contracts, agreements, and standards set forth by the Saudi National SSL. Those contracts, agreements, and standards include dispute resolution policies and procedures employed in any dispute arising from issuing or using a Certificate governed by this CP and CPS. Dispute Resolution mechanism is described in the SSL PKI Dispute Resolution Policy.
<a id="9-14-governing-law"></a>
## 9.14 Governing Law

The laws of the Kingdom of Saudi Arabia govern this CP and CPS.
<a id="9-15-compliance-with-applicable-law"></a>
## 9.15 Compliance with Applicable Law

This CP and CPS is subject to national, state, local, and foreign laws, rules and regulations, ordinances, decrees, and orders, including but not limited to restrictions on exporting or importing software, hardware, or technical information.
<a id="9-16-miscellaneous-provisions"></a>
## 9.16 Miscellaneous Provisions

<a id="9-16-1-entire-agreement"></a>
### 9.16.1 Entire Agreement

No stipulation.
<a id="9-16-2-assignment"></a>
### 9.16.2 Assignment

Except where specified by other contracts, no party may assign or delegate this CP and CPS or any of its rights or duties under this CP and CPS without the prior written consent of the Saudi National SSL.
<a id="9-16-3-severability"></a>
### 9.16.3 Severability

Should it be determined that one section of this CP and CPS is incorrect or invalid, the other sections shall remain in effect until the CP and CPS is updated. The process for updating this CP and CPS is described in Section 9.12.
<a id="9-16-4-enforcement-attorney-fees-and-waiver-of-rights"></a>
### 9.16.4 Enforcement (Attorney Fees and Waiver of Rights)

This document shall be treated according to the laws of the Kingdom of Saudi Arabia. Legal disputes arising from the operation of the Saudi National SSL will be treated according to the laws of the Kingdom of Saudi Arabia.
<a id="9-16-5-force-majeure"></a>
### 9.16.5 Force Majeure

The Saudi National SSL is not in default or liable for any losses, costs, expenses, liabilities, damages, claims, or settlement amounts arising out of or related to delays in performance or from failure to perform or comply with the terms of this CP and CPS or any other related agreement due to any causes beyond its reasonable control, which causes include, without limitation, acts of God, riots and insurrections, terrorist activities, war, accidents, fire, strikes, and other labor difficulties, embargoes, judicial action specifically preventing the operation of the Saudi National SSL, lack of or inability to obtain energy, or utilities, or acts of civil or military authorities, and reasons beyond provisions of the governing law.
<a id="9-17-other-provisions"></a>
## 9.17 Other Provisions

No stipulation.

<a id="appendix---a-certificate-types"></a>
# Appendix - A: Certificate Types
<a id="1-saudi-national-ssl-root-ca-certificate"></a>
## 1 Saudi National SSL Root CA Certificate


| Overview                     | Value                                                                    |
|------------------------------|--------------------------------------------------------------------------|
| CA Name                      | Saudi National SSL Root CA                                               |
| CA Standard                  | X.509 V3                                                                 |
| Serial Number                | Unique random assigned by CA                                             |
| Signature Algorithm          | SHA512WithRSA                                                            |
| Issuer DN (X.500 order)      | C = SA  O = National Information Center  CN = Saudi National SSL Root CA |
| Validity                     | 20 years                                                                 |
| Subject DN (X.500 order)     | C = SA  O = National Information Center  CN = Saudi National SSL Root CA |
| Key Specification            | RSA 4096                                                                 |
| Public key parameter         | 05 00                                                                    |
| Description                  | Trust Anchor for Saudi National SSL Root CA                              |

| Extension Standards          | OID       | Critical     | Value                       |
|------------------------------|-----------|--------------|-----------------------------|
| Authority Key Identifier     | 2.5.29.35 | FALSE        |                             |
| Key Identifier               |           |              | 160-bit SHA-1 hash (Key ID) |
| Basic Constraints            | 2.5.29.19 | TRUE         |                             |
|                              |           | TRUE         |                             |
| Subject Key Identifier       | 2.5.29.14 | FALSE        |                             |
| Key Identifier               |           |              | 160-bit SHA-1 hash (Key ID) |
| Key Usage                    | 2.5.29.15 | TRUE         |                             |
| Key CertSign                 |           |              |                             |
| CRL Sign                     |           |              |                             |


<a id="2-saudi-national-ssl-issuing-ca-certificate"></a>
## 2 Saudi National SSL (Issuing) CA Certificate


| Overview                     | Value                                                                  |
|------------------------------|------------------------------------------------------------------------|
| CA Name                      | Saudi National SSL CA                                                  |
| CA Standard                  | X.509 V3                                                               |
| Serial Number                | Unique random assigned by CA                                           |
| Signature Algorithm          | SHA256WithRSA                                                          |
| Issuer DN (X.500 order)      | C = SA O = National Information Center CN = Saudi National SSL Root CA |
| Validity                     | 10 years                                                               |
| Subject DN (X.500 order)     | C = SA O = National Information Center CN = Saudi National SSL CA      |
| Key Specification            | RSA 3072                                                               |
| Public key parameter         | 05 00                                                                  |
| Description                  | This CA will issue the SSL certificates for the public.                |

| Extension Standards              | OID               | Critical     | Value                                                                                             |
|----------------------------------|-------------------|--------------|---------------------------------------------------------------------------------------------------|
| Authority Information Access     | 1.3.6.1.5.5.7.1.1 | FALSE        |                                                                                                   |
| OCSP Service Locator URI         |                   |              | [http://ocsp.ssl.gov.sa](http://ocsp.ssl.gov.sa/)                                                 |
| CA issuer URI                    |                   |              | <http://ssl.gov.sa/repository/certs/snsslrootca.crt>                                              |
| Authority Key Identifier         | 2.5.29.35         | FALSE        |                                                                                                   |
| Key Identifier                   |                   |              | 160-bit SHA-1 hash (Key ID)                                                                       |
| Basic Constraints                | 2.5.29.19         | TRUE         |                                                                                                   |
| CA                               |                   |              | TRUE                                                                                              |
| Maximum path Length              |                   |              | 0                                                                                                 |
| Certificate Policies             | 2.5.29.32         | FALSE        |                                                                                                   |
| Certificate Policy OID           |                   |              | 2.23.140.1.2.2                                                                                    |
| Certificate Policy OID           |                   |              | 2.16.682.1.101.5000.1.6.1.1                                                                       |
| Certificate Policy OID           |                   |              | 2.16.682.1.101.5000.1.6.1.2 Policy Qualifier ID = CPS;  Qualifier = http://ssl.gov.sa/repository/ |
| CPS URI                          |                   |              | <http://ssl.gov.sa/repository/>                                                                   |
| Subject Key Identifier           | 2.5.29.14         | FALSE        |                                                                                                   |
| Key Identifier                   |                   |              | 160-bit SHA-1 hash (Key ID)                                                                       |
| CRL Distribution Point           | 2.5.29.31         |              |                                                                                                   |
| CRL Distribution Point URI       |                   |              | <http://crl.ssl.gov.sa/snsslrootca.crl>                                                           |
| Key Usage                        | 2.5.29.15         | TRUE         |                                                                                                   |
| Key CertSign                     |                   |              |                                                                                                   |
| CRL Sign                         |                   |              |                                                                                                   |
| Extended Key Usage               | 2.5.29.37         | FALSE        |                                                                                                   |
| Server Authentication            |                   |              |                                                                                                   |


<a id="3-saudi-national-ssl-ov-ssl-end-entity-certificate"></a>
## 3 Saudi National SSL - OV SSL End Entity Certificate


| Overview                     | Value                                                                                                      |
|------------------------------|------------------------------------------------------------------------------------------------------------|
| Profile Name                 | Saudi National SSL OV end-entity certificate                                                               |
| Certificate Standard         | X.509 V3                                                                                                   |
| Serial Number                | Unique random assigned by CA                                                                               |
| Signature Algorithm          | SHA256WithRSA                                                                                              |
| Issuer DN (X.500 order)      | C = SA O = National Information Center CN = Saudi National SSL CA                                          |
| Validity                     | 1 year                                                                                                     |
| Subject DN (X.500 order)     | CN=\<SERVER_FQDN\>, O=\<Organization Name\>, S=\<State or Province name\>, C=\<Organization Country Name\> |
| Key Specification            | RSA 3072                                                                                                   |
| Public Key Parameter         | 05 00                                                                                                      |
| Description                  | Certificate for TLS server                                                                                 |

| Extension Standards              | OID               |       | Value                                                                                             |
|----------------------------------|-------------------|-------|---------------------------------------------------------------------------------------------------|
| Authority Information Access     | 1.3.6.1.5.5.7.1.1 | FALSE |                                                                                                   |
| OCSP Service Locator URI         |                   |       | http://ocsp.ssl.gov.sa                                                                            |
| CA issuer URI                    |                   |       | <http://ssl.gov.sa/repository/certs/snsslca.crt>                                                  |
| Authority Key Identifier         | 2.5.29.35         | FALSE |                                                                                                   |
| Key Identifier                   |                   |       | 160-bit SHA-1 hash (Key ID)                                                                       |
| Basic Constraints                | 2.5.29.19         | TRUE  |                                                                                                   |
| CA                               |                   |       | FALSE                                                                                             |
| Certificate Policies             | 2.5.29.32         | FALSE |                                                                                                   |
| Certificate Policy OID           |                   |       | 2.23.140.1.2.2                                                                                    |
| Certificate Policy OID           |                   |       | 2.16.682.1.101.5000.1.6.1.1                                                                       |
| Certificate Policy OID           |                   |       | 2.16.682.1.101.5000.1.6.1.3 Policy Qualifier ID = CPS;  Qualifier = http://ssl.gov.sa/repository/ |
| CPS URI                          |                   |       | <http://ssl.gov.sa/repository/>                                                                   |
| Subject Key Identifier           | 2.5.29.14         | FALSE |                                                                                                   |
| Key Identifier                   |                   |       | 160-bit SHA-1 hash (Key ID)                                                                       |
| CRL Distribution Point           | 2.5.29.31         | FALSE |                                                                                                   |
| CRL Distribution Point URI       |                   |       | <http://crl.ssl.gov.sa/snsslca.crl>                                                               |
| Key Usage                        | 2.5.29.15         | TRUE  |                                                                                                   |
| Digital Signature                |                   |       |                                                                                                   |
| Key Encipherment                 |                   |       |                                                                                                   |
| Extended Key Usage               | 2.5.29.37         | FALSE |                                                                                                   |
| Server Authentication            |                   |       |                                                                                                   |
| Subject Alternative Name         | 2.5.29.17         | FALSE |                                                                                                   |
| dNSName                          |                   |       | SERVER_FQDN                                                                                       |
| dNSName                          |                   |       | LB_SERVER_FQDN                                                                                    |
| dNSName                          |                   |       | LB_SERVER_FQDN                                                                                    |
| iPAddress                        |                   |       | SERVER_IP                                                                                         |

<a id="4-saudi-national-ssl-root-ca-crl-profile"></a>
## 4 Saudi National SSL Root CA – CRL Profile


| Overview                     | Value                                                                  |
|------------------------------|------------------------------------------------------------------------|
| URL (distribution point)     | <http://crl.ssl.gov.sa/snsslrootca.crl>                                |
| Certificate Standard         | V2                                                                     |
| Signature Algorithm          | SHA512RSA                                                              |
| Issuer DN (X.500 order)      | C = SA O = National Information Center CN = Saudi National SSL Root CA |
| Validity                     | 1 year                                                                 |
| Description                  | CA CRL                                                                 |

| Extension Standards          | OID       | Critical     | Value                           |
|------------------------------|-----------|--------------|---------------------------------|
| Authority Key Identifier     | 2.5.29.35 | FALSE        |                                 |
| Key Identifier               |           |              | 160-bit SHA-1 hash (Key ID)     |
| CRL Number                   | 2.5.29.20 | FALSE        | Sequentially incremented number |
| Other Extensions             | 2.5.29.37 | FALSE        |                                 |

| Revocation List     |                                                                     |
|---------------------|---------------------------------------------------------------------|
| Serial Number       | Serial number of a revoked certificate                              |
| Revocation date     | Date and time from when the certificate is to be considered revoked |
| CRL Reason code     | Reason for revocation as entered by revocation officer              |


<a id="5-saudi-national-ssl-ca-crl-profile"></a>
## 5 Saudi National SSL CA - CRL Profile


| Overview                     | Value                                                             |
|------------------------------|-------------------------------------------------------------------|
| URL (distribution point)     | <http://crl.ssl.gov.sa/snsslca.crl>                               |
| Certificate Standard         | V2                                                                |
| Signature Algorithm          | SHA256RSA                                                         |
| Issuer DN (X.500 order)      | C = SA O = National Information Center CN = Saudi National SSL CA |
| Validity                     | 1 week                                                            |
| Description                  | Issuing CA CRL                                                    |

| Extension Standards            | OID       | Critical                                                            | Value                                                                                                                                             |
|--------------------------------|-----------|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Authority Key Identifier       | 2.5.29.35 | FALSE                                                               |                                                                                                                                                   |
| Key Identifier                 |           |                                                                     | 160-bit SHA-1 hash (Key ID)                                                                                                                       |
| Issuing Distribution Point     | 2.5.29.28 | TRUE                                                                |                                                                                                                                                   |
|                                |           |                                                                     | Distribution Point Name:  Full Name:  URL=http://crl.ssl.gov.sa/snsslca.crl Only Contains User Certs=No Only Contains CA Certs=No Indirect CRL=No |
| Freshest CRL                   | 2.5.29.46 | FALSE                                                               | Distribution Point Name:  Full Name:  URL=http://crl.ssl.gov.sa/deltasnsslca.crl                                                                  |
| CRL Number                     | 2.5.29.20 | FALSE                                                               | Sequentially incremented number                                                                                                                   |
| Other Extensions               | 2.5.29.37 |                                                                     |                                                                                                                                                   |

| Revocation List                |                                                                     |
|--------------------------------|---------------------------------------------------------------------|
| Serial number                  | Serial number of a revoked certificate                              |
| Revocation date                | Date and time from when the certificate is to be considered revoked |
| CRL Reason code                | Reason for revocation as entered by revocation officer              |


<a id="6-saudi-national-ssl-ca-delta-crl-profile"></a>
## 6 Saudi National SSL CA - Delta CRL Profile


| Overview                     | Value                                                                     |
|------------------------------|---------------------------------------------------------------------------|
| URL (distribution point)     | <http://crl.ssl.gov.sa/snsslca.crl>http://crl.ssl.gov.sa/deltasnsslca.crl |
| Certificate Standard         | V2                                                                        |
| Signature Algorithm          | SHA256RSA                                                                 |
| Issuer DN (X.500 order)      | C = SA O = National Information Center CN = Saudi National SSL CA         |
| Validity                     | 30 mins                                                                   |
| Description                  | Issuing CA delta CRL                                                      |

| Extension Standards            | OID       | Critical                                                            | Value                                                                                                                                             |
|--------------------------------|-----------|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Authority Key Identifier       | 2.5.29.35 | FALSE                                                               |                                                                                                                                                   |
| Key Identifier                 |           |                                                                     | 160-bit SHA-1 hash (Key ID)                                                                                                                       |
| Issuing Distribution Point     | 2.5.29.28 | FALSE                                                               |                                                                                                                                                   |
|                                |           |                                                                     | Distribution Point Name:  Full Name:  URL=http://crl.ssl.gov.sa/snsslca.crl Only Contains User Certs=No Only Contains CA Certs=No Indirect CRL=No |
| Delta CRL indicator            | 2.5.29.27 | TRUE                                                                | Minimum Base CRL Number=\<Base CRL Number\>                                                                                                       |
| CRL Number                     | 2.5.29.20 | TRUE                                                                | Sequentially incremented number                                                                                                                   |
| Other Extensions               | 2.5.29.37 |                                                                     |                                                                                                                                                   |

| Revocation List                |                                                                     |
|--------------------------------|---------------------------------------------------------------------|                                                                                                                                                  
| Serial number                  | Serial number of a revoked certificate                              |
| Revocation date                | Date and time from when the certificate is to be considered revoked |
| CRL Reason code                | Reason for revocation as entered by revocation officer              |

<a id="7-saudi-national-ssl-ocsp-responder-profile"></a>
## 7 Saudi National SSL - OCSP Responder Profile


| Overview                     | Value                                                                         |
|------------------------------|-------------------------------------------------------------------------------|
| URL (Distribution point)     | [http://ocsp.ssl.gov.sa](http://ocsp.ssl.gov.sa/)                             |
| Certificate Standard         | X.509 V3                                                                      |
| Serial Number                | Unique random assigned by CA                                                  |
| Signature Algorithm          | SHA256WithRSA                                                                 |
| Issuer DN (X.500 order)      | C = SA O = National Information Center CN = Saudi National SSL CA             |
| Validity                     | 1 year                                                                        |
| Subject DN (X.500 order)     | C = SA O = National Information Center CN = Saudi National SSL OCSP Responder |
| Key Specification            | RSA 3072                                                                      |
| Public key parameter         | 05 00                                                                         |
| Description                  | OCSP responder for Saudi National SSL                                         |

| Extension Standards             | OID                  | Critical     | Value                       |
|---------------------------------|----------------------|--------------|-----------------------------|
| Authority Key Identifier        | 2.5.29.35            | FALSE        |                             |
| Key Identifier                  |                      |              | 160-bit SHA-1 hash (Key ID) |
| OCSP No Revocation Checking     | 1.3.6.1.5.5.7.48.1.5 | FALSE        | 05 00                       |
| Basic Constraints               | 2.5.29.19            | TRUE         |                             |
| CA                              |                      |              | FALSE                       |
| Subject Key Identifier          | 2.5.29.14            | FALSE        |                             |
| Key Identifier                  |                      |              | 160-bit SHA-1 hash (Key ID) |
| Key Usage                       | 2.5.29.15            | TRUE         |                             |
| Digital Signature               |                      |              |                             |
| Extended Key Usage              | 2.5.29.37            | FALSE        |                             |
| OCSP Signing                    |                      |              |                             |
| OCSP Signing                    |                      |              |                             |








