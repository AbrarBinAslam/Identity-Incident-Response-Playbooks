# Identity Incident Response Playbooks

### Enterprise identity incident response playbooks for detecting, containing, investigating, and recovering from identity-based attacks.

---

<p align="center">

# Haris Trust

### *Guarding Digital Trust.*

**Enterprise Identity Security Portfolio**

</p>

---

## Repository Information

| Category | Details |
|----------|---------|
| Level | Beginner → Advanced |
| Reading Time | 45–60 Minutes |
| Hands-on Lab | Yes |
| Enterprise Focus | Yes |
| Interview Preparation | Yes |

---

## About this Repository

Identity attacks are now one of the fastest-growing cyber threats in modern enterprises. Attackers no longer need malware when they can simply steal identities, abuse privileged accounts, exploit weak authentication, or misuse legitimate access.

This repository explains how enterprise security teams respond to identity-related security incidents using structured Incident Response (IR) playbooks.

Whether you are a beginner learning IAM, a SOC analyst investigating suspicious logins, or an Identity Engineer responsible for access governance, understanding identity incident response is an essential enterprise skill.

This repository teaches the complete lifecycle of identity incident handling—from the first alert to full recovery—using practical examples and real-world enterprise scenarios.

---

# Learning Objectives

By the end of this repository, you will understand:

- What Identity Incident Response is
- Why identity incidents are different from traditional cyber incidents
- The Identity Incident Response lifecycle
- Common enterprise identity attack scenarios
- Enterprise incident response playbooks
- Investigation methodology
- Containment strategies
- Recovery procedures
- Lessons learned after an incident
- Enterprise best practices
- Interview-focused concepts

---

# Why Identity Incident Response Matters

Modern enterprises rely on digital identities to access applications, servers, cloud resources, VPNs, databases, and privileged systems.

Every employee account, service account, administrator account, API identity, and machine identity becomes a potential attack target.

If an attacker compromises an identity, they often appear as a legitimate user.

Traditional security tools may not immediately recognize the attack because:

- The attacker uses valid credentials.
- MFA may already be bypassed.
- Access occurs using approved applications.
- Normal administrative tools are abused.
- No malware is installed.

Identity therefore becomes the new security perimeter.

Responding quickly can prevent:

- Data breaches
- Ransomware deployment
- Insider threats
- Privilege escalation
- Regulatory violations
- Financial loss

---

# What is an Identity Security Incident?

An identity incident is any event where an identity, authentication process, authorization mechanism, or privileged account is abused, compromised, or misused.

Examples include:

- Account compromise
- Password spraying
- MFA fatigue attacks
- Impossible travel logins
- Privileged account misuse
- Service account abuse
- Unauthorized role assignments
- Suspicious password resets
- Rogue administrator creation
- OAuth consent phishing
- Token theft
- Session hijacking

---

# Identity Incident Response Lifecycle

```
Preparation
      ↓
Detection
      ↓
Validation
      ↓
Containment
      ↓
Investigation
      ↓
Eradication
      ↓
Recovery
      ↓
Lessons Learned
```

Every enterprise IR process follows this lifecycle, though the tools and teams may differ.

---

# Phase 1 — Preparation

Preparation determines how effectively an organization responds before an incident occurs.

Typical preparation activities include:

- Defined IR procedures
- IAM documentation
- Asset inventory
- User inventory
- PAM implementation
- MFA deployment
- Logging enabled
- SIEM integration
- Security awareness training
- Incident escalation matrix
- Contact lists
- Emergency access procedures

Preparation often decides whether an incident lasts minutes or days.

---

# Phase 2 — Detection

An incident begins with an alert.

Detection sources include:

- Microsoft Entra ID
- Active Directory
- Defender
- Microsoft Sentinel
- Splunk
- QRadar
- Exabeam
- Cortex XDR
- CrowdStrike
- ServiceNow
- User reports
- Helpdesk calls

Example alerts:

- Impossible travel
- Password spray detected
- Multiple failed logins
- New Global Administrator assigned
- Disabled account successfully authenticated
- MFA bypass
- New OAuth application consent
- Privileged role activated
- Kerberos anomalies
- Golden Ticket indicators

---

# Phase 3 — Validation

Not every alert is a security incident.

Analysts validate:

- Is the login legitimate?
- Is the device trusted?
- Was MFA completed?
- Is the IP expected?
- Does user behavior match history?
- Has this occurred before?
- Is it a false positive?

Validation reduces unnecessary response actions.

---

# Phase 4 — Containment

Containment limits attacker movement.

Common actions include:

- Disable account
- Force password reset
- Revoke active sessions
- Block IP address
- Remove privileged roles
- Disable VPN access
- Disable OAuth application
- Rotate credentials
- Lock service account
- Isolate compromised device

Containment should happen quickly while minimizing business disruption.

---

# Phase 5 — Investigation

Investigation answers five critical questions:

## What happened?

Example:

User credentials were stolen through phishing.

---

## When did it happen?

Timeline:

08:10 AM – Phishing email delivered

08:15 AM – User entered credentials

08:18 AM – MFA approved

08:22 AM – Suspicious login

08:25 AM – Privileged access attempted

08:32 AM – SIEM alert generated

08:40 AM – Account disabled

---

## Who was affected?

Possible identities include:

- Employee
- Contractor
- Administrator
- Vendor
- Service Account
- Break Glass Account

---

## How did it happen?

Examples:

- Password reuse
- MFA fatigue
- Phishing
- OAuth abuse
- Insider threat
- Session hijacking
- Token theft
- Credential stuffing

---

## What was impacted?

Determine:

- Systems accessed
- Data viewed
- Roles assigned
- Privileges obtained
- Applications accessed
- Administrative changes made

---

# Phase 6 — Eradication

Once the attacker is contained, remove all traces of compromise.

Typical actions:

- Remove malicious accounts
- Delete persistence mechanisms
- Remove rogue applications
- Revoke refresh tokens
- Rotate passwords
- Rotate secrets
- Rotate certificates
- Remove unauthorized roles
- Remove scheduled tasks
- Update firewall rules

---

# Phase 7 — Recovery

Safely restore business operations.

Recovery includes:

- Restore user access
- Verify account integrity
- Monitor suspicious activity
- Validate MFA enrollment
- Restore normal permissions
- Confirm applications function correctly

Recovery should be carefully monitored.

---

# Phase 8 — Lessons Learned

Every incident improves future defenses.

Typical review questions:

- What worked well?
- What failed?
- Was detection fast enough?
- Were users trained?
- Were logs sufficient?
- Was escalation delayed?
- Should new detections be created?
- Can automation improve response?

---

# Enterprise Identity Playbooks

## Playbook 1 — Compromised User Account

### Detection

- Impossible travel
- Multiple failed logins
- Unusual IP
- Suspicious device

### Immediate Response

- Disable account
- Revoke sessions
- Reset password
- Verify user identity

### Investigation

- Review authentication logs
- Review audit logs
- Review mailbox activity
- Check file downloads

### Recovery

- Re-enable account
- Enforce MFA
- User awareness training

---

## Playbook 2 — Password Spray Attack

### Indicators

- Thousands of failed logins
- One password
- Many users

### Response

- Block IP
- Lock suspicious accounts
- Increase monitoring
- Force password reset if required

---

## Playbook 3 — Privileged Account Compromise

Highest priority incident.

Actions:

- Disable privileged account
- Revoke sessions
- Rotate administrator credentials
- Review privileged actions
- Review domain controller logs
- Review Group Policy changes

---

## Playbook 4 — MFA Fatigue Attack

Indicators:

- Repeated MFA requests
- Unexpected approvals
- User complaints

Response:

- Disable account
- Reset authentication methods
- Re-enroll MFA
- Investigate phishing

---

## Playbook 5 — Service Account Abuse

Indicators:

- Interactive logon
- New privileges
- Unusual execution

Response:

- Disable account
- Rotate secrets
- Review dependent services
- Investigate affected servers

---

## Playbook 6 — OAuth Consent Phishing

Indicators:

- New application consent
- Excessive API permissions
- Email access by third-party application

Response:

- Remove application
- Revoke consent
- Reset credentials
- Review mailbox activity

---

# Enterprise Investigation Checklist

During every investigation ask:

- Who?
- What?
- When?
- Where?
- Why?
- How?

Then verify:

- Source IP
- Device
- Browser
- Location
- Authentication method
- Privilege changes
- Group membership
- Role assignments
- MFA history
- Password resets
- Session activity
- Audit logs

---

# Enterprise Detection Opportunities

Security teams commonly detect:

- Impossible travel
- Password spraying
- Brute force
- MFA bypass
- Disabled account login
- Dormant account activity
- New administrator creation
- Privilege escalation
- Kerberos abuse
- Golden Ticket activity
- Silver Ticket activity
- Pass-the-Hash
- Pass-the-Ticket
- OAuth abuse
- Token replay
- Session hijacking

---

# Enterprise Tools

Common identity investigation tools include:

| Category | Examples |
|----------|----------|
| Identity | Active Directory, Microsoft Entra ID, Okta |
| IAM | SailPoint, Saviynt |
| PAM | Delinea, CyberArk, BeyondTrust |
| SIEM | Microsoft Sentinel, Splunk, QRadar |
| EDR | Microsoft Defender, CrowdStrike, Cortex XDR |
| Ticketing | ServiceNow, Jira |
| Threat Intelligence | VirusTotal, Microsoft Defender TI |

---

# Hands-on Lab

## Scenario

A user reports approving an unexpected MFA notification.

### Objective

Investigate and respond to the incident.

### Tasks

1. Review authentication logs.
2. Identify the login source.
3. Validate MFA activity.
4. Review privileged access.
5. Revoke active sessions.
6. Reset password.
7. Re-register MFA.
8. Document findings.
9. Close the incident.

---

# From the Field

Identity incidents rarely involve a single system. An analyst may start with a SIEM alert, verify authentication events in Entra ID or Active Directory, review endpoint activity in an EDR platform, correlate audit logs, confirm changes through the IAM solution, and coordinate with the helpdesk or infrastructure teams before restoring access. Strong communication, documentation, and evidence preservation are just as important as technical investigation.

---

# Interview Questions

### Beginner

- What is Incident Response?
- What is an identity incident?
- Why are identity attacks difficult to detect?
- What is account compromise?
- What is containment?

### Intermediate

- How would you investigate an impossible travel alert?
- What would you do if a Domain Admin account was compromised?
- How would you investigate repeated MFA prompts?
- Explain the identity incident response lifecycle.
- How do you differentiate a false positive from a true incident?

### Advanced

- How would you build an identity incident response playbook?
- How would you automate account containment?
- What logs are essential for identity investigations?
- How would you investigate OAuth consent phishing?
- How would you improve identity detection coverage after an incident?

---

# Key Takeaways

- Identity is the new security perimeter.
- Speed of response limits attacker impact.
- Detection without validation wastes effort.
- Containment should be fast but controlled.
- Thorough investigations rely on quality logs and timelines.
- Recovery must include verification, not just restoration.
- Every incident should strengthen future defenses through lessons learned and improved playbooks.

---

# References

- NIST SP 800-61 Computer Security Incident Handling Guide
- MITRE ATT&CK Framework
- Microsoft Security Documentation
- Microsoft Entra ID Documentation
- Active Directory Security Best Practices
- OWASP Authentication Cheat Sheet
- CISA Incident Response Guidance

---

# Next Repository

## Repository #

**Identity-Detection-and-Monitoring**

Learn how enterprise organizations design identity detections using SIEM platforms, KQL, SPL, Sigma rules, behavioral analytics, and attack techniques mapped to the MITRE ATT&CK framework.

---

# Haris Trust

### *Guarding Digital Trust.*

**Enterprise Identity Security Portfolio**
