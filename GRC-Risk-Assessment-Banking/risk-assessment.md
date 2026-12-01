# Detailed Risk Assessment

## 1. Business email compromise

**Risk ID:** R-01  
**Vulnerability / scenario:** An employee is tricked into sharing confidential information.  
**Likelihood:** 2 — Moderate  
**Severity:** 2 — Moderate  
**Priority:** 4

### Rationale

The bank has 100 on-premises employees and 20 remote employees handling organisational information. This creates a broad user population that may be targeted through phishing, impersonation or fraudulent email requests. The exemplar assigns a moderate likelihood. The potential impact is assessed as moderate because the described outcome is disclosure of confidential information; the actual impact would depend on what information is disclosed and whether the attacker can use it to initiate fraudulent activity.

### Proposed treatment

- Enable multi-factor authentication for email and other critical accounts.
- Configure anti-phishing, spoofing and attachment/link protection.
- Train employees to identify suspicious messages and verify sensitive requests through a separate trusted channel.
- Establish a process for reporting suspected business email compromise quickly.
- Monitor unusual sign-in activity and mailbox forwarding-rule changes.

## 2. Compromised user database

**Risk ID:** R-02  
**Vulnerability / scenario:** Customer data is poorly encrypted.  
**Likelihood:** 2 — Moderate  
**Severity:** 3 — High / catastrophic  
**Priority:** 6

### Rationale

The bank maintains 2,000 individual and 200 commercial accounts. Poor encryption could increase the likelihood that exposed or accessed customer data can be read and misused. The exemplar assigns moderate likelihood and high severity because compromise could affect a substantial volume of sensitive customer information and create financial, regulatory and reputational consequences.

### Proposed treatment

- Identify customer-data stores and confirm encryption requirements.
- Apply strong encryption to sensitive data at rest and in transit.
- Restrict database access using least privilege and role-based permissions.
- Protect and periodically review encryption keys and secrets.
- Test database access controls and retain evidence of reviews.

## 3. Financial records leak

**Risk ID:** R-03  
**Vulnerability / scenario:** A database server containing backed-up data is publicly accessible.  
**Likelihood:** 3 — High  
**Severity:** 3 — High / catastrophic  
**Priority:** 9

### Rationale

A publicly accessible database server creates a direct exposure path to backed-up financial records. The bank's regulatory obligations and the sensitivity of financial information increase the potential consequences. The exemplar assigns high likelihood and high severity, making this the highest-priority item in the register.

### Proposed treatment

- Remove unnecessary public exposure and restrict access to approved network paths.
- Require strong authentication and least-privilege access.
- Encrypt backup data and protect backup credentials and keys.
- Monitor database and cloud/storage configuration changes.
- Conduct periodic exposure checks and access reviews.
- Test backup restoration and document the results.

## 4. Theft

**Risk ID:** R-04  
**Vulnerability / scenario:** The bank's safe is left unlocked.  
**Likelihood:** 1 — Low / rare  
**Severity:** 3 — High / catastrophic  
**Priority:** 3

### Rationale

An unlocked safe could expose cash or other valuable assets to theft, potentially causing direct financial loss and operational disruption. The exemplar assigns low likelihood because the bank is located in an area with low crime rates. Low likelihood does not mean the vulnerability is acceptable: the potential impact remains high.

### Proposed treatment

- Enforce safe-locking and dual-control procedures where appropriate.
- Restrict safe access to authorised personnel.
- Maintain opening/closing checklists and access logs.
- Use appropriate physical security measures and periodic supervisory checks.
- Record and investigate exceptions to safe-handling procedures.

## 5. Supply chain disruption

**Risk ID:** R-05  
**Vulnerability / scenario:** Deliveries are delayed due to natural disasters.  
**Likelihood:** 1 — Low / rare  
**Severity:** 2 — Moderate  
**Priority:** 2

### Rationale

The bank is located in a coastal area, so severe weather or other natural hazards could disrupt deliveries. The scenario specifically links supply chain disruption to the bank's need to maintain sufficient cash availability. The exemplar assigns low likelihood and moderate severity, reflecting an event that may be infrequent but could still affect business operations if contingency arrangements are inadequate.

### Proposed treatment

- Identify suppliers and delivery routes that are critical to daily operations.
- Assess supplier business-continuity and disaster-recovery arrangements.
- Establish alternative suppliers, routes or emergency replenishment arrangements where feasible.
- Define escalation and contingency procedures for delayed deliveries.
- Review the continuity plan and test it periodically.

## Prioritisation conclusion

The scores rank the risks as follows:

1. **R-03 Financial records leak — 9**
2. **R-02 Compromised user database — 6**
3. **R-01 Business email compromise — 4**
4. **R-04 Theft — 3**
5. **R-05 Supply chain disruption — 2**

The bank should give immediate attention to the publicly accessible database scenario, followed by the customer-data encryption weakness. The lower scores for theft and supply chain disruption should not lead to their omission from treatment planning. Management should consider legal obligations, risk appetite, dependencies and control effectiveness before approving final priorities.
