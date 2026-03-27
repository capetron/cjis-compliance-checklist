# CJIS Compliance Checklist

A comprehensive guide and actionable checklist for compliance with the FBI's Criminal Justice Information Services (CJIS) Security Policy. This resource covers all 13 policy areas, advanced authentication requirements, FIPS 140 encryption standards, personnel security screening, and the relationship between the CJIS Security Policy and NIST SP 800-53.

Maintained by [Petronella Technology Group, Inc.](https://petronellatech.com/compliance/cjis/) (PTG), a compliance and cybersecurity firm led by Craig Petronella with 23+ years of experience helping law enforcement agencies, criminal justice organizations, and their technology partners meet CJIS requirements.

## Table of Contents

- [What Is CJIS?](#what-is-cjis)
- [Who Must Comply with the CJIS Security Policy?](#who-must-comply-with-the-cjis-security-policy)
- [The 13 CJIS Policy Areas](#the-13-cjis-policy-areas)
- [Key CJIS Requirements](#key-cjis-requirements)
- [Advanced Authentication](#advanced-authentication)
- [Encryption Requirements](#encryption-requirements)
- [Personnel Security](#personnel-security)
- [How CJIS Relates to NIST SP 800-53](#how-cjis-relates-to-nist-sp-800-53)
- [CJIS vs. Other Frameworks](#cjis-vs-other-frameworks)
- [CJIS Compliance Checklist](#cjis-compliance-checklist-1)
- [Common CJIS Compliance Challenges](#common-cjis-compliance-challenges)
- [Frequently Asked Questions](#frequently-asked-questions)
- [About Craig Petronella and PTG](#about-craig-petronella-and-ptg)
- [Additional Resources](#additional-resources)

## What Is CJIS?

The Criminal Justice Information Services (CJIS) Division is the largest division of the FBI, serving as the central repository for criminal justice information in the United States. Established in 1992, the CJIS Division operates out of Clarksburg, West Virginia, and manages several critical national databases and systems that law enforcement agencies rely on daily.

The CJIS Security Policy is the set of minimum security requirements for accessing FBI CJIS systems and the criminal justice information (CJI) they contain. The policy is developed and maintained by the CJIS Advisory Policy Board (APB), which includes representatives from local, state, tribal, and federal law enforcement agencies. The current version of the CJIS Security Policy (version 5.9.5, effective October 2024) establishes security standards that all entities accessing CJI must meet, regardless of whether they are a law enforcement agency, a government contractor, or a private sector vendor providing services to criminal justice agencies.

The CJIS Division manages several interconnected systems that generate and store CJI:

- **National Crime Information Center (NCIC)**: A nationwide database of documented criminal justice information, including wanted persons, stolen property, and missing persons records
- **National Instant Criminal Background Check System (NICS)**: Used by Federal Firearms Licensees to determine if a prospective buyer is eligible to purchase a firearm
- **Integrated Automated Fingerprint Identification System (IAFIS) / Next Generation Identification (NGI)**: The world's largest repository of biometric data, including fingerprints, palm prints, and facial recognition data
- **Uniform Crime Reporting (UCR) / National Incident-Based Reporting System (NIBRS)**: Crime statistics reporting systems
- **Law Enforcement Enterprise Portal (LEEP)**: A secure web portal for law enforcement collaboration
- **National Data Exchange (N-DEx)**: An unclassified national information-sharing system

Any organization that accesses these systems or handles the data they produce (Criminal Justice Information, or CJI) must comply with the CJIS Security Policy.

## Who Must Comply with the CJIS Security Policy?

The CJIS Security Policy applies to every entity that accesses, stores, transmits, or processes Criminal Justice Information (CJI). This includes:

- **Law Enforcement Agencies**: Federal, state, local, and tribal law enforcement agencies that access NCIC, NICS, NGI, or other CJIS systems
- **Criminal Justice Agencies**: Courts, prosecutors, public defenders, corrections departments, and other agencies involved in the criminal justice process
- **Noncriminal Justice Agencies (NCJAs)**: Government agencies authorized to access CJI for noncriminal justice purposes (e.g., background checks for employment, licensing)
- **Private Contractors and Vendors**: IT service providers, cloud hosting companies, software vendors, managed service providers, and other private sector entities that provide services to criminal justice agencies and have access to CJI in any form
- **Jail Management System Providers**: Companies providing booking, records management, and inmate management software
- **Records Management System (RMS) Vendors**: Providers of law enforcement records management software
- **Computer-Aided Dispatch (CAD) Vendors**: Providers of dispatch software that interfaces with CJIS systems
- **Body-Worn Camera Vendors**: When body camera footage is stored alongside CJI or when the storage platform has access to CJI
- **Cloud Service Providers**: Any cloud provider hosting systems or data that include CJI

The CJIS Security Policy is not optional. Access to CJIS systems requires a signed CJIS Security Addendum (CSA) and adherence to all applicable policy requirements. Non-compliance can result in loss of access to CJIS systems, which can severely impact law enforcement operations.

## The 13 CJIS Policy Areas

The CJIS Security Policy is organized into 13 policy areas. Each policy area contains specific requirements that must be met:

### Policy Area 1: Information Exchange Agreements

Establishes requirements for formal agreements between agencies and entities that share CJI. All entities accessing CJI must execute information exchange agreements that document the responsibilities of all parties, the authorized purposes for accessing CJI, and the security requirements that must be met.

### Policy Area 2: Security Awareness Training

Requires security awareness training for all personnel who have access to CJI. Training must cover the CJIS Security Policy requirements, including data handling, incident reporting, and acceptable use. Training must be completed within six months of initial assignment and biennially (every two years) thereafter.

### Policy Area 3: Incident Response

Requires the establishment of an incident response capability to detect, report, and respond to security incidents involving CJI. Incidents must be reported to the CJIS Systems Officer (CSO) and the FBI CJIS Division. The incident response plan must address containment, eradication, recovery, and post-incident analysis.

### Policy Area 4: Auditing and Accountability

Requires the implementation of audit logging to record access to CJI and security-relevant events. Audit logs must capture, at minimum: the type of event, when the event occurred, where the event occurred, the source of the event, the outcome of the event, and the identity of any user/subject associated with the event. Logs must be retained for a minimum of one year.

### Policy Area 5: Access Control

Establishes requirements for controlling access to CJI based on the principle of least privilege. Includes requirements for account management, access enforcement, information flow enforcement, separation of duties, and session controls. All access to CJI must be authorized and documented.

### Policy Area 6: Identification and Authentication

Requires unique identification and authentication for all users accessing CJI. This includes advanced authentication (multi-factor) for accessing CJI across a network. Standard passwords must meet minimum complexity requirements (minimum 8 characters with a combination of upper and lowercase letters, numbers, and special characters).

### Policy Area 7: Configuration Management

Requires organizations to establish and maintain baseline configurations for information systems that process, store, or transmit CJI. Changes to system configurations must be documented and controlled. Access restrictions for change management must limit who can modify configurations.

### Policy Area 8: Media Protection

Addresses the protection of CJI stored on physical and digital media. Includes requirements for media access controls, media marking, media storage, media transport, media sanitization and disposal, and the use of removable media.

### Policy Area 9: Physical Protection

Requires physical security controls for facilities that house systems processing, storing, or transmitting CJI. Includes requirements for physical access authorizations, physical access control, monitoring physical access, visitor control, and environmental protection.

### Policy Area 10: Systems and Communications Protection and Information Integrity

Addresses the protection of CJI during transmission and storage. Requires encryption using FIPS 140-2 (or FIPS 140-3) validated modules for CJI in transit and at rest. Includes requirements for boundary protection, partitioning, session integrity, and malicious code protection.

### Policy Area 11: Formal Audits

Establishes requirements for formal audits of CJIS Security Policy compliance. Each CJIS Systems Agency (CSA) must conduct triennial (every three years) audits of their systems and the systems of all agencies and contractors under their purview. The FBI CJIS Division also conducts audits.

### Policy Area 12: Personnel Security

Requires personnel security screening for all individuals with unescorted access to unencrypted CJI. Screening must include, at minimum, a national fingerprint-based records check through the state identification bureau and the FBI. Screening is required before access is granted and must be refreshed periodically.

### Policy Area 13: Mobile Devices

Addresses security requirements specific to mobile devices used to access or store CJI. Includes requirements for mobile device management, wireless access controls, and the use of personal devices (BYOD policies). Wireless connections must use the latest security protocols.

## Key CJIS Requirements

### Criminal Justice Information (CJI) Categories

CJI encompasses several categories of data, each with specific handling requirements:

- **Criminal History Record Information (CHRI)**: Arrest records, disposition data, correctional status, and related information derived from fingerprint-based transactions
- **National Crime Information Center (NCIC) Data**: Wanted persons, missing persons, stolen property, gang members, and other records in the NCIC database
- **Identity History Summary (Rap Sheet)**: An individual's criminal history compiled from submissions by criminal justice agencies
- **Biometric Data**: Fingerprints, palm prints, and facial recognition data maintained in the NGI system
- **NICS Data**: Background check information from the National Instant Criminal Background Check System

### The CJIS Security Addendum (CSA)

The CJIS Security Addendum is a mandatory agreement that must be executed by all private contractors and noncriminal justice agencies before they can access CJI. The CSA:

- Requires the signatory to comply with the CJIS Security Policy
- Must be signed by all personnel of the contractor or agency who will have access to CJI
- Remains in effect for the duration of the contractual relationship
- Must be maintained on file and available for audit review
- Requires the contractor to return or destroy all CJI upon contract termination

### Minimum Password Requirements

The CJIS Security Policy mandates the following password standards:

- Minimum 8 characters for standard accounts
- Combination of uppercase letters, lowercase letters, numbers, and special characters
- Password expiration every 90 days (or use of multi-factor authentication)
- Account lockout after a maximum of 5 consecutive invalid access attempts
- Lockout duration of at least 30 minutes (or until an administrator unlocks the account)

## Advanced Authentication

Advanced authentication is one of the most important and frequently discussed requirements in the CJIS Security Policy. It requires multi-factor authentication for any access to CJI that traverses a network (i.e., when the user is not physically present at the device where CJI is stored).

### When Advanced Authentication Is Required

- Accessing CJI from any location outside a physically secure location (e.g., remote access, mobile access)
- Accessing CJI from within a physically secure location but through a network connection (unless specifically exempted by the CSO)
- Accessing web-based CJIS applications
- Any situation where the user's identity cannot be verified through physical presence

### Acceptable Authentication Factors

Advanced authentication requires at least two of the following three factor types:

1. **Something You Know**: Password, PIN, passphrase
2. **Something You Have**: Hardware token, smart card, mobile device with authenticator app, one-time password (OTP) device
3. **Something You Are**: Fingerprint, iris scan, facial recognition, voiceprint

### Implementation Considerations

- Certificate-based authentication satisfies the advanced authentication requirement when properly implemented
- Risk-based authentication (adaptive MFA) may be used with CSO approval
- The authentication mechanism must use FIPS 140-2 validated cryptographic modules
- Biometric authentication systems must comply with NIST SP 800-76 standards

## Encryption Requirements

The CJIS Security Policy mandates FIPS 140-2 (or FIPS 140-3) validated encryption for CJI:

### Data in Transit

- All CJI transmitted over any network must be encrypted using a FIPS 140-2 validated cryptographic module
- TLS 1.2 or higher is required for web-based transmissions
- IPsec VPN with FIPS-validated modules is acceptable for network-to-network communications
- Wireless transmissions containing CJI must use WPA2-Enterprise or WPA3 with FIPS-validated modules

### Data at Rest

- CJI stored on any device outside a physically secure location must be encrypted using a FIPS 140-2 validated cryptographic module
- Full-disk encryption or file/folder-level encryption are both acceptable
- Encryption is required for CJI on laptops, mobile devices, removable media, and cloud storage
- CJI stored within a physically secure location is exempt from the encryption-at-rest requirement, provided physical access controls are adequate

### Key Management

- Encryption keys must be managed in accordance with NIST SP 800-57
- Keys must be protected from unauthorized access
- Key rotation procedures must be documented and followed
- Compromised keys must be revoked and replaced immediately

## Personnel Security

Personnel security is a foundational requirement of the CJIS Security Policy and distinguishes it from many other cybersecurity frameworks.

### Fingerprint-Based Background Checks

- All personnel with unescorted access to unencrypted CJI must undergo a state and national fingerprint-based records check
- The check must be completed before CJI access is granted
- Checks must be processed through the appropriate state identification bureau and the FBI
- Results must be reviewed by an authorized criminal justice agency official

### Who Requires Screening

- Law enforcement officers and staff (typically screened at hiring)
- IT personnel who administer systems containing CJI
- Contractor personnel (IT vendors, software developers, managed service providers) with access to unencrypted CJI
- Janitorial and maintenance staff with unescorted access to areas where CJI is displayed or stored unencrypted
- Any individual with logical or physical access to unencrypted CJI

### Disqualifying Criteria

While specific disqualifying criteria vary by state and agency, the CJIS Security Policy states that access to CJI must be denied to individuals with a felony conviction and may be denied based on other criminal history findings, at the discretion of the authorizing agency.

### Ongoing Personnel Security

- Organizations must have procedures for immediately revoking CJI access when personnel separate or change roles
- Periodic re-screening is recommended (specific intervals set by the CSA/CSO)
- Personnel must acknowledge the CJIS Security Addendum and sign it individually

## How CJIS Relates to NIST SP 800-53

The CJIS Security Policy draws extensively from NIST SP 800-53, and many of its 13 policy areas directly correspond to NIST SP 800-53 control families:

| CJIS Policy Area | NIST SP 800-53 Control Families |
|---|---|
| PA 1: Information Exchange Agreements | SA-9 (External Information System Services), CA-3 (Information Exchange) |
| PA 2: Security Awareness Training | AT-1, AT-2 (Security Awareness Training), AT-3 (Role-Based Security Training) |
| PA 3: Incident Response | IR-1 through IR-8 (Incident Response family) |
| PA 4: Auditing and Accountability | AU-1 through AU-12 (Audit and Accountability family) |
| PA 5: Access Control | AC-1 through AC-25 (Access Control family) |
| PA 6: Identification and Authentication | IA-1 through IA-12 (Identification and Authentication family) |
| PA 7: Configuration Management | CM-1 through CM-11 (Configuration Management family) |
| PA 8: Media Protection | MP-1 through MP-8 (Media Protection family) |
| PA 9: Physical Protection | PE-1 through PE-20 (Physical and Environmental Protection family) |
| PA 10: SC and Information Integrity | SC-1 through SC-44, SI-1 through SI-16 (System/Communications Protection, System/Information Integrity) |
| PA 11: Formal Audits | CA-1 through CA-9 (Assessment, Authorization, and Monitoring family) |
| PA 12: Personnel Security | PS-1 through PS-9 (Personnel Security family) |
| PA 13: Mobile Devices | AC-19 (Access Control for Mobile Devices), SC-8 (Transmission Confidentiality) |

Organizations that have already implemented NIST SP 800-53 controls will find substantial overlap with CJIS requirements. However, CJIS adds specific parameters and requirements (particularly around fingerprint-based background checks and specific encryption standards) that go beyond or differ from standard NIST SP 800-53 implementations.

PTG's AI-powered compliance tools can automatically map existing NIST SP 800-53 or NIST SP 800-171 implementations to CJIS Security Policy requirements, identifying gaps and accelerating compliance readiness.

## CJIS vs. Other Frameworks

| Feature | CJIS Security Policy | NIST SP 800-171 | FedRAMP Moderate | HIPAA Security Rule |
|---|---|---|---|---|
| Governing Body | FBI CJIS Division | NIST / DoD | GSA / JAB | HHS / OCR |
| Applicability | CJI access entities | CUI handlers (DoD contractors) | Federal cloud services | Healthcare entities / BAs |
| Protected Data | CJI (criminal records, biometrics) | CUI | Federal information | PHI |
| Based On | NIST SP 800-53 (selected controls) | NIST SP 800-53 Moderate baseline | NIST SP 800-53 + FedRAMP params | Mapped to 800-53 via SP 800-66 |
| Background Checks | Fingerprint-based, mandatory | Not specified | Background investigations | Not specified |
| MFA | Required (advanced authentication) | Required | Required | Not explicitly required |
| Encryption Standard | FIPS 140-2/140-3 validated | FIPS-validated recommended | FIPS 140-2/140-3 validated | Addressable |
| Audit Frequency | Triennial | Per CMMC schedule | Annual + monthly ConMon | Not specified (annual risk analysis) |
| Training Frequency | Within 6 months, then biennial | Annual | Annual | Annual |

## CJIS Compliance Checklist

See the detailed [compliance-checklist.md](compliance-checklist.md) file in this repository for a comprehensive, actionable checklist covering all 13 CJIS policy areas. Key phases include:

1. **Governance and Agreements**: Information exchange agreements, CJIS Security Addendum
2. **Personnel Security**: Fingerprint-based background checks, security awareness training
3. **Access Controls**: Least privilege, advanced authentication, account management
4. **Technical Controls**: Encryption, auditing, configuration management, media protection
5. **Physical Security**: Facility access, visitor control, environmental protection
6. **Incident Response**: Detection, reporting, containment, recovery
7. **Ongoing Compliance**: Formal audits, continuous monitoring, policy updates

## Common CJIS Compliance Challenges

### Challenge 1: Advanced Authentication Deployment

Implementing multi-factor authentication across diverse law enforcement environments, including mobile data terminals (MDTs) in patrol cars, dispatch centers, booking stations, and remote access scenarios, is technically complex. Different form factors require different authentication approaches, and the authentication mechanism must use FIPS 140-2 validated modules. PTG helps agencies design and deploy MFA solutions tailored to their operational environment.

### Challenge 2: Vendor and Contractor Compliance

Law enforcement agencies rely on numerous technology vendors (RMS, CAD, JMS, body camera, cloud hosting) that access CJI. Ensuring all vendors meet CJIS requirements, sign the CJIS Security Addendum, and submit to fingerprint-based background checks is a significant administrative and operational challenge. PTG's patented compliance tools streamline vendor assessment and ongoing monitoring.

### Challenge 3: Cloud Migration

Moving CJI systems to the cloud introduces additional compliance considerations around data location, personnel screening of cloud provider staff, encryption implementation, and audit logging. PTG's expertise in both cloud security and CJIS compliance helps agencies navigate these complexities. PTG's own on-premise AI infrastructure demonstrates that organizations can maintain full control over sensitive data while leveraging modern technology.

### Challenge 4: Personnel Screening for Contractors

The fingerprint-based background check requirement applies to all contractor personnel with access to unencrypted CJI, including IT administrators, helpdesk staff, and software developers. Coordinating these checks, especially for large vendors with distributed workforces, can be time-consuming and logistically challenging.

### Challenge 5: Triennial Audit Preparation

CJIS compliance is audited on a triennial cycle by the CJIS Systems Agency. Many organizations struggle to maintain documentation, evidence, and continuous compliance between audits. PTG's AI-powered continuous monitoring and automated compliance documentation ensure that organizations are audit-ready at all times, not just during audit preparation.

## Frequently Asked Questions

**Q: Does CJIS apply to my organization if we are not a law enforcement agency?**
A: Yes, if your organization accesses, stores, transmits, or processes Criminal Justice Information (CJI) in any form. This includes IT service providers, cloud hosting companies, software vendors (RMS, CAD, JMS), managed service providers, and any contractor providing services to criminal justice agencies that involves CJI access.

**Q: What is the CJIS Security Addendum and who needs to sign it?**
A: The CJIS Security Addendum (CSA) is a contractual agreement required by the CJIS Security Policy. All private contractors and noncriminal justice agencies must execute the CSA before accessing CJI. Every individual employee of the contractor who will have access to CJI must personally sign the CSA.

**Q: Do all of my employees need fingerprint-based background checks?**
A: Only employees who have unescorted access to unencrypted CJI need fingerprint-based background checks. If you can technically and physically ensure that certain employees never access unencrypted CJI (e.g., through encryption, access controls, and physical separation), those employees may not require screening. However, the safest approach is to screen all employees who could potentially encounter CJI.

**Q: Can I use a commercial cloud service (AWS, Azure, GCP) for CJI?**
A: Yes, but the cloud service provider must comply with all CJIS Security Policy requirements, including executing the CJIS Security Addendum, submitting relevant personnel to fingerprint-based background checks, implementing FIPS 140-2 validated encryption, and meeting all 13 policy area requirements. AWS GovCloud, Microsoft Azure Government, and Google Cloud's Assured Workloads offer CJIS-compliant configurations.

**Q: What encryption standard does CJIS require?**
A: The CJIS Security Policy requires FIPS 140-2 (or FIPS 140-3) validated encryption. This means the cryptographic module used for encryption must have been tested and validated by a NIST-accredited laboratory and listed on the NIST Cryptographic Module Validation Program (CMVP) list. Simply using an AES-256 algorithm is not sufficient; the specific implementation must be FIPS-validated.

**Q: How often are CJIS audits conducted?**
A: The CJIS Security Policy requires triennial (every three years) audits conducted by the CJIS Systems Agency (CSA) in each state. Additionally, the FBI CJIS Division conducts its own audit program. Many states also conduct more frequent reviews. Organizations should maintain continuous compliance rather than preparing only before scheduled audits.

**Q: What are the consequences of CJIS non-compliance?**
A: Non-compliance can result in loss of access to CJIS systems (NCIC, NICS, NGI), which can severely impact law enforcement operations. For vendors and contractors, non-compliance can mean loss of contracts with criminal justice agencies. There is no direct monetary fine under the CJIS Security Policy itself, but agencies may be sanctioned and contractors may face breach of contract claims.

**Q: How does CJIS relate to CMMC?**
A: CJIS and CMMC serve different purposes and protect different categories of information. CJIS protects Criminal Justice Information, while CMMC protects Controlled Unclassified Information (CUI) in the defense industrial base. However, both draw heavily from NIST SP 800-53, and organizations subject to both will find significant overlap in their security control implementations. PTG helps organizations build unified compliance programs that address multiple frameworks simultaneously.

**Q: Is the CJIS Security Policy the same in every state?**
A: The CJIS Security Policy establishes minimum requirements that apply nationwide. However, individual states can (and often do) implement additional requirements through their CJIS Systems Agency. Some states have more stringent requirements for background checks, training frequency, or specific technical controls. Always check with your state CSA for any additional requirements.

## About Craig Petronella and PTG

This checklist is maintained by **Craig Petronella**, founder of Petronella Technology Group, Inc. Craig brings deep expertise to compliance consulting:

- **CMMC Registered Practitioner** (RP)
- **Licensed Digital Forensic Examiner** (#604180)
- **Cisco CCNA, CWNE** certified
- **MIT Artificial Intelligence Certificate** holder
- **Amazon #1 Best-Selling Author** of 14+ cybersecurity books
- **23+ years in cybersecurity**, helping organizations of all sizes achieve and maintain compliance

### Why PTG for CJIS Compliance?

**AI-Powered Compliance**: PTG uses its own private AI fleet, including on-premise LLMs and custom GPU infrastructure, to accelerate CJIS compliance assessments, automate policy mapping, and continuously monitor security posture. No other firm in the Triangle has this capability.

**Patented Technology Stack**: PTG's proprietary and patented security tools automate what competitors do manually, from configuration baseline monitoring to audit evidence collection, dramatically reducing the burden of maintaining CJIS compliance.

**Licensed Digital Forensic Examiner**: When a security incident involving CJI occurs, PTG has the forensic expertise to investigate, preserve evidence, and support the required reporting to the CJIS Division. Craig Petronella's digital forensic license (#604180) ensures investigations meet chain-of-custody and evidentiary standards.

**AI + Cybersecurity Combined**: PTG is one of the only firms that combines AI development (custom AI agents, private LLMs, GPU hosting) with cybersecurity and compliance. This enables PTG to deploy intelligent monitoring and automation that traditional compliance firms cannot offer.

**Fleet Infrastructure**: PTG's on-premise AI infrastructure (GPU clusters, private cloud) demonstrates that sensitive criminal justice data can be processed using cutting-edge technology without compromising security or compliance.

**SMB Focus**: PTG makes enterprise-grade compliance accessible to small and mid-size agencies and their technology partners that face the same CJIS requirements as large metropolitan departments.

### Get Started

Call **919-348-4912** or visit [https://petronellatech.com/compliance/cjis/](https://petronellatech.com/compliance/cjis/) to schedule a free CJIS compliance assessment.

Explore PTG's full compliance service offerings at [https://petronellatech.com/compliance/packages/](https://petronellatech.com/compliance/packages/).

## Additional Resources

- [FBI CJIS Security Policy (Current Version)](https://www.fbi.gov/services/cjis/cjis-security-policy-resource-center)
- [CJIS Security Policy Resource Center](https://www.fbi.gov/services/cjis)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [NIST SP 800-63 Digital Identity Guidelines](https://csrc.nist.gov/publications/detail/sp/800-63/4/final)
- [NIST FIPS 140-2 Cryptographic Module Validation Program](https://csrc.nist.gov/projects/cryptographic-module-validation-program)
- [NIST SP 800-88 Media Sanitization Guidelines](https://csrc.nist.gov/publications/detail/sp/800-88/rev-1/final)
- [PTG NIST SP 800-53 Guide](https://petronellatech.com/compliance/nist-800-53-compliance/)
- [PTG CMMC Compliance Hub](https://petronellatech.com/compliance/cmmc/)
- [PTG Compliance Services](https://petronellatech.com/compliance/)
- [PTG AI Services](https://petronellatech.com/ai/)
- [PTG Cybersecurity Services](https://petronellatech.com/cybersecurity/)
- [PTG Managed IT Services](https://petronellatech.com/managed-it/)

## About Petronella Technology Group, Inc.

**Petronella Technology Group, Inc.**
5540 Centerview Dr. Suite 200
Raleigh, NC 27606
Phone: 919-348-4912
Web: [https://petronellatech.com](https://petronellatech.com)

PTG provides cybersecurity, compliance, AI, and managed IT services to organizations nationwide. With a unique combination of AI-powered compliance automation, patented security tools, and licensed digital forensic expertise, PTG helps law enforcement agencies, criminal justice organizations, and their technology partners achieve and maintain compliance with CJIS, NIST, CMMC, FedRAMP, and other frameworks.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

Last Reviewed: March 2026
