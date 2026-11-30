# 🔐 PAPER 3 – MODULE 2
# 🌐 Understand Identity & Access Management (IAM)

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Cybersecurity-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Topic-IAM-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner-success?style=for-the-badge" />
</p>

---

## 📌 Overview

**Identity and Access Management (IAM)** is a security framework used to manage digital identities and control access to an organization's systems, applications, networks, and cloud resources.

IAM ensures that the **right person gets the right access to the right resource at the right time.**

---

## 📑 Table of Contents

- [1. 🔑 What is IAM?](#1--what-is-iam)
- [2. 🔐 Authentication Concepts](#2--authentication-concepts)
- [3. 🛡️ Authorization Concepts](#3-️-authorization-concepts)
- [4. 🔄 Identity Lifecycle](#4--identity-lifecycle)
- [5. ⚖️ Access Governance](#5-️-access-governance)
- [6. 🎯 IAM in Cybersecurity](#6--iam-in-cybersecurity)
- [7. 📝 Quick Revision](#7--quick-revision)

---

# 1. 🔑 What is IAM?

**IAM (Identity and Access Management)** is a framework of policies, technologies, and processes used to manage user identities and control access to organizational resources.

It helps organizations ensure that only authorized users can access specific resources.

### 🏢 Example

Consider an organization with three employees:

| Employee | Department | Access |
|:---|:---|:---|
| 👤 Employee A | HR | Employee records |
| 👤 Employee B | IT | Development servers |
| 👤 Employee C | Finance | Financial records |

IAM ensures that each employee can access only the resources required for their job.

### ⚙️ Main Components of IAM

| Component | Description |
|:---|:---|
| 🪪 Identity Management | Managing user identities |
| 🔐 Authentication | Verifying user identity |
| 🛡️ Authorization | Determining user permissions |
| 🚧 Access Control | Enforcing access restrictions |
| 📊 Auditing | Tracking and reviewing access activities |

### ⭐ Why is IAM Important?

1. Prevents unauthorized access.
2. Protects sensitive information.
3. Reduces insider threats.
4. Controls employee permissions.
5. Helps organizations meet security and compliance requirements.

---

# 2. 🔐 Authentication Concepts

**Authentication** is the process of verifying the identity of a user, device, or system.

> 💡 In simple words: Authentication answers the question **"Who are you?"**

### 2.1 🔑 Authentication Factors

There are three common categories of authentication factors.

| Factor | Description | Example |
|:---|:---|:---|
| 🧠 Something you know | Information you remember | Password, PIN |
| 📱 Something you have | Something you possess | Security key, OTP device |
| 👤 Something you are | Biometric characteristics | Fingerprint, face recognition |

### 2.2 🔐 Types of Authentication

**1. Single-Factor Authentication (SFA)**

Uses only one authentication factor.

Example: Logging in using only a password.

**2. Two-Factor Authentication (2FA)**

Uses two different authentication factors.

Example:
- Password
- Authenticator app verification

**3. Multi-Factor Authentication (MFA)**

Uses two or more different authentication factors.

Example:
- Password
- Hardware security key
- Biometric verification

### 2.3 🌐 Other Authentication Concepts

| Technology | Description |
|:---|:---|
| SSO | Allows users to access multiple applications using one login session |
| LDAP | Protocol used to access and manage directory information |
| Kerberos | Network authentication protocol that uses tickets |
| Active Directory | Microsoft directory service for managing users, computers, groups, and access |
| SAML | Standard used to exchange authentication and authorization information |
| OAuth 2.0 | Authorization framework that allows applications to access resources on behalf of users |
| OpenID Connect (OIDC) | Authentication layer built on OAuth 2.0 |

### 2.4 🔄 Single Sign-On (SSO)

SSO allows a user to authenticate once and access multiple connected applications without repeatedly entering credentials.

**Example:**

A company employee logs into the company portal and can access:
- 📧 Email
- 👥 HR application
- 📋 Project management system
- ☁️ Cloud dashboard

The user doesn't need to log in separately to every application.

### 2.5 🏢 Active Directory (AD)

Active Directory is a directory service developed by Microsoft for managing users, computers, groups, and resources in a Windows domain environment.

**Main Functions:**
- User account management
- Group management
- Authentication
- Access control
- Group Policy management

**Example:** An organization can create accounts for employees and control which computers, folders, and applications they can access.

---

# 3. 🛡️ Authorization Concepts

**Authorization** is the process of determining what an authenticated user is allowed to access or perform.

> 💡 In simple words: Authorization answers the question **"What are you allowed to do?"**

### 🏢 Example

Consider three users accessing a company system.

| User | Permissions |
|:---|:---|
| 👑 Admin | Create, read, update, delete |
| 👤 Employee | View and update own details |
| 👁️ Guest | View public information |

All three users may successfully authenticate, but their permissions are different.

### 3.1 🔒 Types of Access Control Models

**1. RBAC (Role-Based Access Control)**

Permissions are assigned based on user roles.

Example:
- Admin → Administrative permissions.
- Developer → Development resources.
- HR → Employee records.

**2. ABAC (Attribute-Based Access Control)**

Access is granted based on attributes such as:
- User department
- Job role
- Location
- Time
- Resource classification

**3. DAC (Discretionary Access Control)**

Resource owners decide who can access their resources.

Example: A file owner gives another employee permission to view a document.

**4. MAC (Mandatory Access Control)**

Access is controlled through centrally defined security policies and classifications.

Example: Military systems use security classifications such as Confidential, Secret, and Top Secret.

### 3.2 ⚔️ Authentication vs Authorization

| Authentication 🔐 | Authorization 🛡️ |
|:---|:---|
| Verifies identity | Determines permissions |
| Who are you? | What can you access? |
| Happens first | Follows authentication |
| Example: Password | Example: Admin permission |

---

# 4. 🔄 Identity Lifecycle

Identity Lifecycle Management refers to managing a user's digital identity throughout their relationship with an organization.

It generally includes three major stages.

### 4.1 🟢 Provisioning (Joiner)

Provisioning is the process of creating a new user account and assigning the required permissions.

**Example:** A new employee joins a company.

- Create an employee account.
- Assign a username and credentials.
- Add the employee to the required groups.
- Grant access to necessary applications.

### 4.2 🟡 Modification (Mover)

Modification involves updating user permissions when an employee changes roles or departments.

**Example:** An employee moves from HR to IT.

- Remove unnecessary HR permissions.
- Assign required IT permissions.
- Update group memberships.
- Grant access to development resources.

### 4.3 🔴 Deprovisioning (Leaver)

Deprovisioning is the process of disabling or removing access when an employee leaves an organization.

**Example:** An employee resigns.

- Disable the employee account.
- Revoke application access.
- Remove unnecessary permissions.
- Revoke active sessions and credentials.
- Preserve required records according to retention policies.

### 📊 Identity Lifecycle Flow

```text
       👤 NEW EMPLOYEE
              |
              ▼
     🟢 PROVISIONING
       (JOINER)
              |
              ▼
      🏢 ACTIVE EMPLOYEE
              |
              ▼
     🟡 MODIFICATION
       (MOVER)
              |
              ▼
      🏢 UPDATED ACCESS
              |
              ▼
     🔴 DEPROVISIONING
       (LEAVER)
              |
              ▼
       🚫 ACCESS REVOKED
```

### ⚙️ Important Identity Lifecycle Activities

| Activity | Purpose |
|:---|:---|
| Account Creation | Creating user identities |
| Permission Assignment | Providing required access |
| Password Management | Managing authentication credentials |
| Role Changes | Updating permissions |
| Account Disabling | Temporarily preventing access |
| Access Revocation | Removing permissions |
| Account Deletion | Removing accounts according to retention policies |

> ⚠️ **Security Importance:** Proper identity lifecycle management prevents former employees and unauthorized users from retaining access to company resources.

---

# 5. ⚖️ Access Governance

Access Governance is the process of ensuring that users have appropriate access to organizational resources according to security policies.

It helps organizations monitor, review, and control user permissions.

### 5.1 🔐 Least Privilege Principle

The Principle of Least Privilege (PoLP) means users should receive only the minimum permissions required to perform their jobs.

**Example:** A normal employee does not need administrator privileges to read company documents.

### 5.2 📋 Access Reviews

Access reviews involve regularly checking whether users still need their assigned permissions.

**Example:** The security team checks whether employees still require access to financial records.

### 5.3 ⚖️ Separation of Duties (SoD)

Separation of Duties means dividing sensitive responsibilities among multiple people to prevent misuse or fraud.

**Example:**
- Employee A requests a payment.
- Employee B approves the payment.

One person cannot control the entire process.

### 5.4 🔑 Privileged Access Management (PAM)

PAM is a security approach used to manage and monitor accounts with highly elevated permissions.

**Examples of privileged accounts:**
- Administrator accounts
- Root accounts
- Database administrator accounts
- Domain administrator accounts

**Why PAM is Important:**
1. Protects privileged accounts.
2. Controls administrator access.
3. Monitors privileged activities.
4. Reduces the risk of unauthorized administrative actions.

### 5.5 📊 Auditing and Monitoring

Auditing and monitoring involve recording and reviewing access activities to identify suspicious behavior.

**Examples:**
- Multiple failed login attempts.
- Login from unusual locations.
- Unauthorized permission changes.
- Unexpected administrator activity.

### 🏢 Example of Access Governance

Suppose a company has 100 employees.

| User Category | Number of Users | Access |
|:---|---:|:---|
| Administrators | 10 | Administrative permissions |
| Finance Employees | 30 | Financial records |
| Normal Employees | 60 | Standard employee permissions |

The security team regularly reviews these permissions to ensure nobody has unnecessary access.

---

# 6. 🎯 IAM in Cybersecurity

IAM plays an important role in different areas of cybersecurity.

| Area | IAM Usage |
|:---|:---|
| ☁️ Cloud Security | Managing AWS, Azure, and GCP identities |
| 🏢 Active Directory | Managing domain users and groups |
| 🌐 Web Security | Managing application authentication |
| 🖥️ Network Security | Controlling network access |
| 🏬 Enterprise Security | Managing employee identities |
| 🎯 Red Team | Assessing identity and access-control weaknesses |

### 6.1 🧰 Important IAM Technologies

| Technology | Purpose |
|:---|:---|
| Microsoft Active Directory | Centralized directory and identity management |
| Microsoft Entra ID | Cloud-based identity and access management |
| AWS IAM | Managing AWS users, roles, and permissions |
| Okta | Identity management and SSO |
| Keycloak | Open-source identity and access management |

### 6.2 🎯 IAM and Red Team Security

IAM is particularly important in Red Team assessments because identity and access weaknesses can create security risks.

**Examples of security issues to understand:**

- Excessive user permissions.
- Weak authentication policies.
- Misconfigured access controls.
- Unnecessary privileged accounts.
- Inactive accounts that retain access.
- Poorly managed service accounts.

Understanding IAM helps security professionals evaluate how effectively an organization protects its identities and resources.

---

# 7. 📝 Quick Revision

| Term | Meaning |
|:---|:---|
| IAM | Identity and Access Management |
| Authentication | Verifying identity |
| Authorization | Determining permissions |
| SSO | Single Sign-On |
| MFA | Multi-Factor Authentication |
| RBAC | Role-Based Access Control |
| ABAC | Attribute-Based Access Control |
| DAC | Discretionary Access Control |
| MAC | Mandatory Access Control |
| LDAP | Lightweight Directory Access Protocol |
| PAM | Privileged Access Management |
| SAML | Security Assertion Markup Language |
| OIDC | OpenID Connect |
| Provisioning | Creating accounts and granting access |
| Deprovisioning | Removing user access |
| PoLP | Principle of Least Privilege |
| SoD | Separation of Duties |

## ⭐ Important Points to Remember

1. IAM manages identities and controls access.
2. Authentication verifies who a user is.
3. Authorization determines what a user can access.
4. SSO allows access to multiple applications through one login session.
5. RBAC assigns permissions based on roles.
6. Identity lifecycle includes Joiner, Mover, and Leaver.
7. Least Privilege ensures users receive only necessary permissions.
8. PAM protects privileged accounts.
9. Access Governance ensures permissions are properly managed and reviewed.

---

<p align="center">

## 🏆 MODULE 2 COMPLETED

**Understand Identity & Access Management (IAM)**

🔐 Learn • Practice • Secure

</p>

---
