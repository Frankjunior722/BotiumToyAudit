# Botium Toy Audit

### **Scenario**
>Botium Toys is a small U.S. business that develops and sells toys. The business has a single physical location, which serves as their main office, a storefront, and warehouse for their products. However, Botium Toy’s online presence has grown, attracting customers in the U.S. and abroad. As a result, their information technology (IT) department is under increasing pressure to support their online market worldwide. The manager of the IT department has decided that an internal IT audit needs to be conducted. She's worried about maintaining compliance and business operations as the company grows without a clear plan. She believes an internal audit can help better secure the company’s infrastructure and help them identify and mitigate potential risks, threats, or vulnerabilities to critical assets. The manager is also interested in ensuring that they comply with regulations related to internally processing and accepting online payments and conducting business in the European Union (E.U.). The IT manager starts by implementing the National Institute of Standards and Technology Cybersecurity Framework (NIST CSF), establishing an audit scope and goals, listing assets currently managed by the IT department, and completing a risk assessment. The goal of the audit is to provide an overview of the risks and/or fines that the company might experience due to the current state of their security posture. Your task is to review the IT manager’s scope, goals, and risk assessment report. Then, perform an internal audit by completing a controls and compliance checklist.

### **Scope:**
>The scope of this audit is defined as the entire security program at Botium Toys.
This includes their assets like employee equipment and devices, their internal network,
and their systems. You will need to review the assets Botium Toys has and the controls
and compliance practices they have in place.

### **Goals:** 
>Assess existing assets and complete the controls and compliance checklist to
determine which controls and compliance best practices that need to be implemented
to improve Botium Toys’ security posture.


### **Current assets**
Assets managed by the IT Department include:
- On-premises equipment for in-office business needs
- Employee equipment: end-user devices (desktops/laptops, smartphones), remote workstations, headsets, cables, keyboards, mice, docking stations, surveillance cameras, etc.
- Storefront products available for retail sale on site and online; stored in the company’s adjoining warehouse
- Management of systems, software, and services: accounting, telecommunication, database, security, ecommerce, and inventory management
- Internet access
- Internal network
- Data retention and storage
- Legacy system maintenance: end-of-life systems that require human monitoring

### **Risk assessment**
### *Risk description*
>Currently, there is inadequate management of assets. Additionally, Botium Toys does
not have all of the proper controls in place and may not be fully compliant with U.S. and
international regulations and standards.


### *Control best practices*
>The first of the five functions of the NIST CSF is Identify. Botium Toys will need to
dedicate resources to identify assets so they can appropriately manage them.
Additionally, they will need to classify existing assets and determine the impact of the
loss of existing assets, including systems, on business continuity.


### *Risk score*
>On a scale of 1 to 10, the risk score is 8, which is fairly high. This is due to a lack of
controls and adherence to compliance best practices.


### *Additional comments*
The potential impact from the loss of an asset is rated as medium, because the IT
department does not know which assets would be at risk. The risk to assets or fines
from governing bodies is high because Botium Toys does not have all of the necessary
controls in place and is not fully adhering to best practices related to compliance
regulations that keep critical data private/secure. Review the following bullet points for
specific details:
- Currently, all Botium Toys employees have access to internally stored data and may be able to access cardholder data and customers’ PII/SPII.

- Encryption is not currently used to ensure confidentiality of customers’ credit card information that is accepted, processed, transmitted, and stored locally in the company’s internal database.

- Access controls pertaining to least privilege and separation of duties have not been implemented.

- The IT department has ensured availability and integrated controls to ensure data integrity.

- The IT department has a firewall that blocks traffic based on an appropriately defined set of security rules.

- Antivirus software is installed and monitored regularly by the IT department.

- The IT department has not installed an intrusion detection system (IDS).

- There are no disaster recovery plans currently in place, and the company does not have backups of critical data.

- The IT department has established a plan to notify E.U. customers within 72 hours if there is a security breach. Additionally, privacy policies, procedures, and processes have been developed and are enforced among IT department members/other employees, to properly document and maintain data.

- Although a password policy exists, its requirements are nominal and not in line with current minimum password complexity requirements (e.g., at least eight characters, a combination of letters and at least one number; special characters).

- There is no centralized password management system that enforces the password policy’s minimum requirements, which sometimes affects productivity when employees/vendors submit a ticket to the IT department to recover or reset a password.
- While legacy systems are monitored and maintained, there is no regular schedule in place for these tasks and intervention methods are unclear.

- The store’s physical location, which includes Botium Toys’ main offices, store front, and warehouse of products, has sufficient locks, up-to-date closed-circuit television (CCTV) surveillance, as well as functioning fire detection and prevention systems.


## Audit Work Performed 

### **Controls Assessment Checklist**

This section answers the question:

**Are these controls currently implemented and in place within Botium Toys' operations?**
'X' marks for the corresponding answer

| Yes | No | Control Name | Comments on Control |
|------|------|-------------|-------------------|
|  | X | Least privilege | All employees have access to internally stored data and customers' PII and SII; access to data needs to be limited to only authorized employees, while they are only allowed to access the data they need to perform a task. |
|  | X | Encryption | Currently, encryption is not being used. Therefore, encryption should be implemented to improve the confidentiality of customers' sensitive information. |
|  | X | Separation of duties | Separation of duties should be implemented to limit illegal activities and fraudulent actions being carried out within the company to ensure the continuity of business operations. |
| X |  | Firewall | The current firewall implemented blocks traffic based on an appropriately defined set of security rules. |
| X |  | Antivirus | Anti-virus software is installed and is being monitored regularly by the IT department. |
|  | X | Intrusion Detection System (IDS) | IDS is needed to help the IT department identify possible intrusion by threat actors. |
|  | X | Disaster Recovery Plans | There are no disaster recovery plans implemented. These needs to be implemented to ensure business continuity. Should there be a time when systems and data are being compromised, attacked, lost, or stolen? |
|  | X | Backups | The IT department should leverage on backups of critical data to ensure business continuity in situations of stolen data, compromised data, data loss and breaches. |
|  | X | Password Policies | There should be an improvement in the password policies, allowing stricter password requirements from the employees to protect them from secure data or asset access from intruders and threat actors. |
|  | X | Password Management System | The IT department should implement this control to assist the employees or vendors with password issues like recovery or reset passwords and ensure business continuity. |
|  | X | Monitoring, maintenance and intervention of legacy systems | While the legacy systems are being monitored and maintained, there should be a frequent schedule to carry out this task. Clear intervention procedures or policies to reduce the risk of breaching the systems. |
| X |  | Locks | The physical location of the store, which includes main offices, store front, warehouse of products, has sufficient locks. |
| X |  | Closed-circuit television (CCTV) surveillance | The physical location of the store has a functioning CCTV installed. |


## Compliance with the Payment Card Industry Data Security Standard (PCI DSS)

This section answers the question:

**Does Botium Toys currently comply with the compliance best practice?**

| Yes | No | Best Practice | Explanation |
|------|------|-------------|-------------|
|  | X | Only authorized users have access to customers' credit card information. | Currently, all employees at Botium Toys have access to the company's internal data. |
|  | X | Credit card information is accepted, processed, transmitted, and stored internally, in a secure environment. | Credit card information is currently accessible by any employee and is not being encrypted. To improve the confidentiality of this information. |
|  | X | Data encryption procedures implementation to better secure credit card transaction touchpoints and data. | Encryption is not being used to safeguard customers' financial information and enhance its confidentiality. |
|  | X | Adopt secure password management policies. | There is no password management system in place, and there is no compliance with password policies to ensure stricter password requirements. |


## Compliance with General Data Protection Regulation (GDPR)

| Yes | No | Best Practice | Explanation |
|------|------|-------------|-------------|
|  | X | E.U. customers' data is kept private/secured. | The company does not currently use encryption to better ensure the confidentiality of customers' financial information. |
| X |  | There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. | There is a plan to notify E.U. customers within 72 hours of a data breach. |
|  | X | Ensure data is properly classified and inventoried. | Current assets have been inventoried, but not classified. |
| X |  | Enforce privacy policies, procedures, and processes to properly document and maintain data. | Privacy policies, procedures, and processes have been developed and enforced among IT team members and other employees, as needed. |

## Compliance with System and Organizations Controls (SOC Type 1, SOC Type 2)

| Yes | No | Best Practice | Explanation |
|------|------|-------------|-------------|
|  | X | User access policies are established. | Separation of duties, as well as Controls of Least Privilege are not currently in place; internally stored data are accessible to all employees. |
| X |  | Data integrity ensures the data is consistent, complete, accurate, and has been validated. | Data integrity is in place at Botium Toys. |
|  | X | Data is available to individuals authorized to access it. | Internal data is available to all employees; access needs to be limited to only the data needed to carry out a task to authorized users. |
|  | X | Sensitive data (PII/SPII) is confidential/private. | Encryption is not currently implemented to ensure PII and SPII confidentiality. |

## Recommendation

The company should establish disaster recovery plans and create backups of all perceived critical data to avoid or minimize disruptions of business continuity in the event of cyberattacks or other security incidents. It should also implement the principle of separation of duties to reduce the chances of illegal and fraudulent activities. Regular monitoring and maintenance of legacy systems should be conducted according to a defined schedule to detect and address potential vulnerabilities. Additionally, the organization's password policy should mandate complex passwords requirements and, implement password management system. Access to data should be restricted to authorized persons only, with permissions granted based on the principle of least privilege to enhance security and protect sensitive information. Botium Toys company should implement encryption of data and asset to improve confidentiality. Assets also need to be properly classified within the company to help spot additional controls that may need to be implemented to improve their security posture.



[⬅️ Back to Profile](https://github.com/Frankjunior722/Frankjunior722)
