# CJIS Compliance Checklist

A step-by-step actionable checklist covering all 13 policy areas of the FBI CJIS Security Policy for law enforcement agencies, criminal justice organizations, and their technology partners.

Maintained by [Petronella Technology Group, Inc.](https://petronellatech.com/compliance/cjis/) | Call 919-348-4912 for a free CJIS compliance assessment.

---

## Policy Area 1: Information Exchange Agreements

### 1.1 Agreements and Governance

- [ ] Identify all entities with which your organization shares CJI
- [ ] Execute information exchange agreements with all entities that access or share CJI
- [ ] Ensure agreements include:
  - [ ] Security requirements (reference to CJIS Security Policy)
  - [ ] Authorized purposes for accessing CJI
  - [ ] Responsibilities of all parties
  - [ ] Sanctions for non-compliance
  - [ ] Termination procedures and CJI return/destruction requirements
- [ ] Designate a Terminal Agency Coordinator (TAC) or Local Agency Security Officer (LASO)
- [ ] Maintain current contact information for the state CJIS Systems Officer (CSO)
- [ ] Ensure all contractors execute the CJIS Security Addendum (CSA)
- [ ] Collect individual CSA signatures from all contractor personnel with CJI access
- [ ] Maintain copies of all agreements and CSA forms on file for audit review
- [ ] Review and renew agreements as required (at least triennially)

## Policy Area 2: Security Awareness Training

### 2.1 Training Program

- [ ] Develop a CJIS-specific security awareness training program covering:
  - [ ] Overview of the CJIS Security Policy and its applicability
  - [ ] Definitions and categories of CJI
  - [ ] Rules of behavior for CJI access and handling
  - [ ] Proper handling, storage, and transmission of CJI
  - [ ] Recognizing and reporting security incidents
  - [ ] Social engineering and phishing awareness
  - [ ] Password security and advanced authentication requirements
  - [ ] Physical security responsibilities
  - [ ] Media handling and disposal procedures
  - [ ] Consequences of non-compliance
- [ ] Deliver initial training within six months of personnel gaining CJI access
- [ ] Deliver refresher training biennially (every two years)
- [ ] Provide training to all personnel with access to CJI (employees, contractors, volunteers)
- [ ] Maintain training completion records including:
  - [ ] Employee/contractor name
  - [ ] Date of training
  - [ ] Topics covered
  - [ ] Training method (classroom, online, etc.)
- [ ] Retain training records for a minimum of three years
- [ ] Update training content when the CJIS Security Policy is revised

## Policy Area 3: Incident Response

### 3.1 Incident Response Plan

- [ ] Develop a written incident response plan that addresses:
  - [ ] Incident detection and identification procedures
  - [ ] Incident classification and severity levels
  - [ ] Roles and responsibilities of the incident response team
  - [ ] Containment procedures to limit damage
  - [ ] Eradication procedures to remove the threat
  - [ ] Recovery procedures to restore normal operations
  - [ ] Evidence collection and preservation procedures
  - [ ] Chain of custody documentation
  - [ ] Post-incident analysis (lessons learned)
- [ ] Include notification requirements:
  - [ ] Report security incidents to the CJIS Systems Officer (CSO) within required timelines
  - [ ] Report incidents involving CJI to the FBI CJIS Division ISO
  - [ ] Notify affected agencies and individuals as required by law
- [ ] Identify and train incident response team members
- [ ] Conduct incident response testing at least annually (tabletop exercises or functional tests)
- [ ] Update the plan based on lessons learned from exercises and actual incidents
- [ ] Maintain an incident log documenting all security events and response actions

## Policy Area 4: Auditing and Accountability

### 4.1 Audit Logging

- [ ] Enable audit logging on all systems that process, store, or transmit CJI
- [ ] Configure audit logs to capture the following events at minimum:
  - [ ] Successful and failed login attempts
  - [ ] Access to CJI (read, create, modify, delete)
  - [ ] Administrative actions (account creation, privilege changes, configuration changes)
  - [ ] System events (startup, shutdown, error conditions)
  - [ ] Security-relevant events (policy violations, intrusion detection alerts)
- [ ] Ensure each audit record includes:
  - [ ] Type of event
  - [ ] Date and time of the event
  - [ ] Where the event occurred (system, location)
  - [ ] Source of the event
  - [ ] Outcome of the event (success or failure)
  - [ ] Identity of the user/subject associated with the event
- [ ] Protect audit logs from unauthorized access, modification, and deletion
- [ ] Retain audit logs for a minimum of one year
- [ ] Implement automated alerting for critical security events
- [ ] Review audit logs regularly (weekly minimum for security events)
- [ ] Designate personnel responsible for audit log review and management

### 4.2 Accountability

- [ ] Assign unique user IDs to all personnel with CJI access (no shared accounts)
- [ ] Ensure all actions on CJI systems are attributable to a specific individual
- [ ] Document user-to-ID mapping and maintain current records
- [ ] Implement session recording or enhanced logging for privileged accounts (recommended)

## Policy Area 5: Access Control

### 5.1 Account Management

- [ ] Establish formal procedures for creating, modifying, and disabling user accounts
- [ ] Approve all new accounts through a documented authorization process
- [ ] Assign access based on the principle of least privilege (minimum access necessary for job function)
- [ ] Implement separation of duties for critical functions
- [ ] Conduct access reviews at least every 90 days
- [ ] Disable accounts immediately upon personnel separation or role change
- [ ] Disable inactive accounts after 90 days of inactivity
- [ ] Remove or disable temporary/guest accounts after expiration

### 5.2 Access Enforcement

- [ ] Implement role-based access controls (RBAC) for CJI systems
- [ ] Restrict CJI access to authorized personnel with a valid need-to-know and need-to-access
- [ ] Implement information flow controls to prevent unauthorized CJI disclosure
- [ ] Configure automatic session lock after 30 minutes of inactivity
- [ ] Configure automatic session termination after a defined period
- [ ] Limit concurrent sessions per user (where technically feasible)
- [ ] Display a system use notification banner before granting access to CJI systems
- [ ] Implement remote access controls:
  - [ ] VPN with FIPS-validated encryption for remote CJI access
  - [ ] Advanced authentication for all remote access sessions
  - [ ] Restrict remote access to authorized devices
  - [ ] Log and monitor all remote access sessions

## Policy Area 6: Identification and Authentication

### 6.1 Standard Authentication

- [ ] Require unique user identification for all CJI system users
- [ ] Implement password policies meeting CJIS minimum requirements:
  - [ ] Minimum 8 characters
  - [ ] Combination of uppercase and lowercase letters, numbers, and special characters
  - [ ] Password change every 90 days (or implement advanced authentication)
  - [ ] Prohibit reuse of last 10 passwords
  - [ ] Account lockout after maximum 5 consecutive failed attempts
  - [ ] Lockout duration of minimum 30 minutes
- [ ] Store passwords using one-way cryptographic hashing (never store plaintext passwords)
- [ ] Protect passwords during transmission using encryption

### 6.2 Advanced Authentication (Multi-Factor)

- [ ] Implement advanced authentication (MFA) for all CJI access across a network
- [ ] Ensure MFA uses at least two different authentication factor types:
  - [ ] Something you know (password, PIN)
  - [ ] Something you have (hardware token, authenticator app, smart card)
  - [ ] Something you are (fingerprint, iris scan, facial recognition)
- [ ] Ensure authentication mechanisms use FIPS 140-2 validated cryptographic modules
- [ ] Deploy MFA for the following access scenarios:
  - [ ] Remote access to CJI systems (VPN, web portal)
  - [ ] Access to CJI from mobile devices
  - [ ] Access to CJI applications from within the network (unless physically secured)
  - [ ] Administrative access to CJI infrastructure
- [ ] Test MFA functionality regularly and maintain backup authentication methods
- [ ] Document MFA implementation details for audit evidence

## Policy Area 7: Configuration Management

### 7.1 Baseline Configuration

- [ ] Establish and document baseline configurations for all CJI systems:
  - [ ] Operating systems (servers, workstations, mobile devices)
  - [ ] Network devices (firewalls, routers, switches)
  - [ ] Applications (RMS, CAD, JMS, database systems)
- [ ] Use industry-recognized hardening guides (CIS Benchmarks, DISA STIGs) as starting points
- [ ] Remove unnecessary services, ports, protocols, and software from all CJI systems
- [ ] Document deviations from baseline configurations with justification

### 7.2 Change Management

- [ ] Implement a formal change management process for CJI systems
- [ ] Require documented change requests with impact analysis before implementation
- [ ] Test changes in a non-production environment before deployment (where feasible)
- [ ] Maintain a log of all configuration changes with who, what, when, and why
- [ ] Implement automated configuration monitoring to detect unauthorized changes (recommended)
- [ ] Restrict configuration change privileges to authorized personnel only

### 7.3 Patch Management

- [ ] Establish a patch management process for all CJI systems
- [ ] Monitor for security advisories and patches from all software/hardware vendors
- [ ] Apply critical security patches within 30 days of release (or implement compensating controls)
- [ ] Test patches before deployment (where feasible)
- [ ] Document all patching activities and any exceptions with risk justification

## Policy Area 8: Media Protection

### 8.1 Media Controls

- [ ] Restrict access to CJI media (physical and digital) to authorized personnel
- [ ] Mark all media containing CJI with appropriate handling labels
- [ ] Secure CJI media in locked containers or rooms when not in use
- [ ] Control the transport of CJI media outside secure areas:
  - [ ] Use encrypted containers or channels for electronic media
  - [ ] Use tamper-evident packaging for physical media
  - [ ] Track media in transit with chain of custody documentation
- [ ] Restrict the use of removable media (USB drives, external hard drives) on CJI systems

### 8.2 Media Sanitization and Disposal

- [ ] Implement media sanitization procedures compliant with NIST SP 800-88:
  - [ ] Clear: Overwrite data on media to be reused within the organization
  - [ ] Purge: Degauss or use cryptographic erase for media to be reused outside the organization
  - [ ] Destroy: Physically destroy media at end of life (shred, incinerate, disintegrate)
- [ ] Document all media sanitization and destruction activities:
  - [ ] Media type and description
  - [ ] Sanitization/destruction method used
  - [ ] Date of sanitization/destruction
  - [ ] Name of person who performed the action
  - [ ] Verification of sanitization (if applicable)
- [ ] Retain sanitization/destruction records for a minimum of three years

## Policy Area 9: Physical Protection

### 9.1 Physical Access Controls

- [ ] Identify all facilities and areas where CJI is processed, stored, or transmitted
- [ ] Implement physical access controls for CJI areas:
  - [ ] Badge readers, cipher locks, or key controls at entry points
  - [ ] Maintain current access authorization lists
  - [ ] Review and update access lists at least annually
- [ ] Control and monitor visitor access:
  - [ ] Require visitors to sign in and sign out
  - [ ] Escort visitors in areas containing CJI
  - [ ] Issue and collect visitor badges
  - [ ] Maintain visitor logs for a minimum of one year
- [ ] Implement physical monitoring:
  - [ ] Video surveillance at entry points to CJI areas (recommended)
  - [ ] Intrusion detection alarms on server rooms and data centers

### 9.2 Environmental Protection

- [ ] Implement environmental controls for CJI facilities:
  - [ ] Temperature and humidity controls for server rooms
  - [ ] Fire suppression systems
  - [ ] Uninterruptible power supply (UPS) for critical systems
  - [ ] Emergency power (generator) for extended outages (recommended)
  - [ ] Water detection sensors in server rooms

## Policy Area 10: Systems and Communications Protection

### 10.1 Encryption

- [ ] Implement FIPS 140-2 (or FIPS 140-3) validated encryption for all CJI in transit:
  - [ ] TLS 1.2 or higher for web-based communications
  - [ ] IPsec VPN with FIPS-validated modules for network-to-network connections
  - [ ] WPA2-Enterprise or WPA3 for wireless networks carrying CJI
  - [ ] Encrypted email for CJI transmitted via email
- [ ] Implement FIPS 140-2 validated encryption for CJI at rest (outside physically secure locations):
  - [ ] Full-disk encryption on laptops and mobile devices
  - [ ] Database encryption for CJI databases on portable or remote systems
  - [ ] Encrypt CJI on removable media
  - [ ] Encrypt CJI in cloud storage environments
- [ ] Verify that all encryption products are listed on the NIST CMVP validated modules list
- [ ] Document encryption implementations including certificate numbers

### 10.2 Boundary Protection

- [ ] Implement firewalls at network boundaries where CJI systems connect to external networks
- [ ] Configure firewall rules to deny by default and allow by exception
- [ ] Monitor and control communications at network boundaries
- [ ] Implement intrusion detection/prevention systems (IDS/IPS) at network boundaries
- [ ] Implement DMZ architecture for publicly accessible systems
- [ ] Segment CJI systems from general-purpose networks

### 10.3 Malicious Code Protection

- [ ] Deploy antivirus/anti-malware software on all CJI systems (servers, workstations, mobile devices)
- [ ] Configure automatic signature/definition updates (at least daily)
- [ ] Enable real-time scanning of files and email attachments
- [ ] Conduct regular full-system scans (at least weekly)
- [ ] Configure automatic alerting for malware detections

### 10.4 Information Integrity

- [ ] Implement mechanisms to detect unauthorized changes to CJI
- [ ] Enable file integrity monitoring (FIM) on critical CJI systems (recommended)
- [ ] Implement input validation on CJI applications to prevent injection attacks
- [ ] Deploy web application firewalls for CJI web applications (recommended)

## Policy Area 11: Formal Audits

### 11.1 Audit Preparation

- [ ] Determine your audit cycle (triennial at minimum, per your state CSA requirements)
- [ ] Maintain continuous compliance documentation (do not wait for audit notification)
- [ ] Prepare audit evidence for all 13 policy areas:
  - [ ] Policies and procedures documentation
  - [ ] Training records
  - [ ] Access control records and lists
  - [ ] System configurations and baseline documentation
  - [ ] Encryption implementation evidence
  - [ ] Background check records (fingerprint-based)
  - [ ] Information exchange agreements and CSA forms
  - [ ] Incident response plan and test results
  - [ ] Audit log samples and review documentation
  - [ ] Media sanitization records
  - [ ] Physical security documentation
  - [ ] Network diagrams and data flow diagrams
  - [ ] Patch management records
- [ ] Conduct internal self-assessments annually against the CJIS Security Policy
- [ ] Remediate findings from internal assessments before the formal audit

### 11.2 During the Audit

- [ ] Provide auditors with access to all requested documentation and systems
- [ ] Make key personnel available for interviews
- [ ] Document any findings and the organization's response
- [ ] Develop a corrective action plan for any deficiencies identified

### 11.3 Post-Audit

- [ ] Implement corrective actions within the timelines specified by the auditors/CSA
- [ ] Document corrective action implementation and evidence of completion
- [ ] Report corrective action status to the CSA as required
- [ ] Incorporate lessons learned into the ongoing compliance program

## Policy Area 12: Personnel Security

### 12.1 Fingerprint-Based Background Checks

- [ ] Identify all personnel requiring fingerprint-based background checks:
  - [ ] All employees with unescorted access to unencrypted CJI
  - [ ] All contractor personnel with access to unencrypted CJI
  - [ ] All IT administrators of CJI systems
  - [ ] Janitorial/maintenance staff with unescorted access to CJI areas (if CJI is unencrypted)
- [ ] Coordinate fingerprint collection and submission through the appropriate criminal justice agency
- [ ] Submit fingerprints for state and national (FBI) records check
- [ ] Ensure background checks are completed BEFORE granting CJI access
- [ ] Review background check results per agency disqualifying criteria
- [ ] Document background check completion and results (retain securely)
- [ ] Implement re-screening at intervals required by your state CSA

### 12.2 Personnel Actions

- [ ] Implement procedures for immediate CJI access revocation upon:
  - [ ] Employee/contractor termination
  - [ ] Transfer to a position that does not require CJI access
  - [ ] Identification of disqualifying criminal history
  - [ ] Violation of security policies
- [ ] Collect all CJI-related materials (badges, tokens, devices) upon separation
- [ ] Disable all system accounts within 24 hours of separation (same day preferred)
- [ ] Document all personnel actions related to CJI access changes

## Policy Area 13: Mobile Devices

### 13.1 Mobile Device Security

- [ ] Establish a mobile device policy addressing CJI access from mobile devices
- [ ] Implement mobile device management (MDM) for all devices accessing CJI:
  - [ ] Remote wipe capability
  - [ ] Device encryption enforcement
  - [ ] Application whitelisting/blacklisting
  - [ ] Password/PIN enforcement
  - [ ] Jailbreak/root detection
- [ ] Require advanced authentication for CJI access from mobile devices
- [ ] Encrypt all CJI stored on mobile devices using FIPS 140-2 validated modules
- [ ] Disable Bluetooth and NFC when not required for authorized purposes

### 13.2 Wireless Security

- [ ] Use WPA2-Enterprise or WPA3 for wireless networks carrying CJI
- [ ] Disable SSID broadcasting for CJI wireless networks (recommended)
- [ ] Implement wireless intrusion detection
- [ ] Conduct periodic wireless security scans for rogue access points
- [ ] Separate CJI wireless networks from guest and general-purpose wireless networks

### 13.3 Bring Your Own Device (BYOD)

- [ ] Establish a BYOD policy addressing CJI access (if BYOD is permitted)
- [ ] If BYOD is allowed:
  - [ ] Require MDM enrollment for all personal devices accessing CJI
  - [ ] Require device encryption
  - [ ] Require advanced authentication
  - [ ] Implement containerization to separate CJI from personal data
  - [ ] Require remote wipe consent
  - [ ] Conduct regular security compliance checks on enrolled devices
- [ ] If BYOD is not allowed, enforce the prohibition through technical controls

---

## Need Help with CJIS Compliance?

Petronella Technology Group, Inc. provides comprehensive CJIS compliance services, from initial assessment through audit preparation and continuous monitoring.

**Call 919-348-4912** or visit [https://petronellatech.com/compliance/cjis/](https://petronellatech.com/compliance/cjis/) to schedule a free compliance assessment.

**Petronella Technology Group, Inc.**
5540 Centerview Dr. Suite 200, Raleigh, NC 27606
[https://petronellatech.com](https://petronellatech.com)

Last Reviewed: March 2026
