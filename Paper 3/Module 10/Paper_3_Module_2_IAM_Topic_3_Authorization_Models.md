# 🔐 Paper 3 -- Module 2: IAM

## 🎯 Topic 3: Understand Authorization Models

> 💡 **Core Concept:** Authorization determines what an authenticated
> user is allowed to access and what actions they are allowed to
> perform.

## 🧠 Authentication vs Authorization

  Authentication 🔑   Authorization 🛡️
  ------------------- --------------------
  Who are you?        What can you do?
  Verifies identity   Checks permissions
  Login process       Access control

**Example:** When you log in to AWS, authentication verifies your
identity, while authorization determines whether you can access EC2,
create S3 buckets, or manage IAM users.

------------------------------------------------------------------------

## 📚 Table of Contents

1.  [Role-Based Access Control
    (RBAC)](#1-role-based-access-control-rbac)
2.  [Principle of Least Privilege](#2-principle-of-least-privilege)
3.  [Access Management](#3-access-management)
4.  [Permission Assignment](#4-permission-assignment)
5.  [Security Implications](#5-security-implications)
6.  [Quick Revision](#6-quick-revision)
7.  [ACE Interview Preparation](#7-ace-interview-preparation)

------------------------------------------------------------------------

# 1. Role-Based Access Control (RBAC)

> ⭐ **Important Concept**

**RBAC** is an authorization model in which permissions are assigned to
roles rather than directly to individual users.

Users receive permissions based on their assigned roles.

### ⚙️ How RBAC Works

**Users → Roles → Permissions**

### 🏢 Real-World Example

Consider a company with three different roles:

  Role           Permissions
  -------------- --------------------------------
  👑 Admin       Manage users and systems
  💻 Developer   Access development resources
  👤 Employee    Access basic company resources

If an employee becomes a developer, the administrator can assign the
Developer role instead of manually assigning every permission.

### ✅ Advantages of RBAC

-   Simplifies permission management.
-   Reduces administrative workload.
-   Helps enforce least privilege.
-   Makes access control easier to audit.

**☁️ AWS Example:** IAM policies can be attached to IAM roles, allowing
users or services to obtain permissions through those roles.

------------------------------------------------------------------------

# 2. Principle of Least Privilege (PoLP)

> ⭐ **Very Important**

The Principle of Least Privilege means:

**Give users, applications, and systems only the minimum permissions
required to perform their tasks.**

### 🏢 Example

Imagine a company has a database developer.

**Required permissions:** - Read database records. - Update database
records.

**Unnecessary permissions:** - Delete IAM users. - Manage billing. -
Change security configurations.

### 🎯 Why Is It Important?

1.  Reduces the attack surface.
2.  Limits damage if an account is compromised.
3.  Prevents unauthorized activities.
4.  Reduces insider threats.
5.  Helps contain security incidents.

### 🔥 Cybersecurity Scenario

Suppose an attacker compromises an employee account.

-   **Without least privilege:** The attacker might gain extensive
    administrative access.
-   **With least privilege:** The attacker's access is limited to the
    permissions assigned to that account.

------------------------------------------------------------------------

# 3. Access Management

Access Management is the process of controlling and monitoring who can
access organizational resources and what they can do.

It involves managing user identities, permissions, and access throughout
their lifecycle.

### 🔄 Major Activities

  Activity              Purpose
  --------------------- --------------------------------------------
  User Provisioning     Creating user accounts and granting access
  User Deprovisioning   Removing access when users leave
  Access Reviews        Reviewing existing permissions
  Authentication        Verifying user identities
  Authorization         Controlling permitted actions
  Access Monitoring     Monitoring user access activities

### 🏢 Real-World Example

A new developer joins a company:

1.  **Account Creation:** Administrator creates a user account.
2.  **Role Assignment:** Developer receives the Developer role.
3.  **Permission Assignment:** Required permissions are granted.
4.  **Monitoring:** User activities are monitored.
5.  **Deprovisioning:** When the developer leaves, access is revoked.

This entire process is part of Access Management.

------------------------------------------------------------------------

# 4. Permission Assignment

Permission Assignment is the process of granting specific privileges to
users, roles, or applications.

A permission defines what action an identity can perform on a resource.

### 🔑 Common Permission Types

  Permission   Meaning
  ------------ -----------------------------------
  👁️ Read      View information
  ✏️ Write     Modify information
  ▶️ Execute   Run a program or process
  🗑️ Delete    Remove information
  ➕ Create    Create new resources
  ⚙️ Manage    Configure or administer resources

### 🏢 Example: File Permissions

Imagine a company has a confidential employee file.

  User         Permissions
  ------------ ----------------------------
  HR Manager   Read, Write, Delete
  Employee     Read their own information
  Developer    No access

### ⚙️ How Are Permissions Assigned?

-   Direct user permissions.
-   Role-based permissions.
-   Group-based permissions.
-   Policies.

### ☁️ AWS IAM Example

AWS IAM policies use JSON documents to define permissions.

  Element     Purpose
  ----------- ---------------------------------------
  Effect      Allow or Deny
  Action      What operation is permitted or denied
  Resource    Which resource is affected
  Condition   Additional requirements for access

------------------------------------------------------------------------

# 5. Security Implications

> 🚨 **Security Critical**

Security implications refer to the potential security risks and
consequences associated with authorization and permission management.

Incorrect authorization can expose sensitive resources and create
opportunities for attackers.

### 🚨 Common Security Risks

#### 1. Privilege Escalation

When a user or attacker gains permissions beyond their authorized level.

**Example:** A normal employee obtains administrative privileges.

#### 2. Excessive Permissions

Giving users more permissions than they need.

**Example:** A developer receives full administrator access when they
only need access to development resources.

#### 3. Broken Access Control

When an application fails to properly enforce authorization rules.

**Example:** A normal user accesses another user's confidential
information.

#### 4. Insider Threats

An authorized employee misuses their legitimate access to perform
unauthorized activities.

#### 5. Permission Misconfiguration

Incorrectly configured permissions accidentally expose sensitive
resources.

### 🛡️ Security Best Practices

-   Follow the Principle of Least Privilege.
-   Regularly review user permissions.
-   Remove unused accounts and permissions.
-   Implement RBAC wherever appropriate.
-   Monitor access logs.
-   Use MFA for sensitive accounts.
-   Separate administrative and normal user accounts.

------------------------------------------------------------------------

# 6. Quick Revision

> 🧠 **Exam Preparation**

  Topic                   Key Idea
  ----------------------- ----------------------------------------
  RBAC                    Permissions based on roles
  Least Privilege         Minimum required permissions
  Access Management       Controlling and monitoring access
  Permission Assignment   Granting specific privileges
  Security Implications   Risks caused by improper authorization

### 🧠 Remember These Five Points

-   **RBAC** → Who gets which role?
-   **Least Privilege** → What is the minimum access needed?
-   **Access Management** → Who can access what?
-   **Permission Assignment** → Which actions are allowed?
-   **Security Implications** → What can go wrong?

------------------------------------------------------------------------

# 7. ACE Interview Preparation

Test your understanding with these questions.

### 📝 Mini ACE Test

**Q1.** A developer needs access to an S3 bucket but receives full AWS
administrator access. Which principle is being violated?

-   A. RBAC
-   B. Principle of Least Privilege
-   C. Authentication
-   D. Identity Federation

**Q2.** An employee changes departments. The administrator assigns a new
role instead of manually changing individual permissions. Which model is
being used?

-   A. DAC
-   B. MAC
-   C. RBAC
-   D. ABAC

**Q3.** A normal user can view another customer's private records
because the application does not check ownership. What is this?

-   A. Broken Access Control
-   B. MFA Failure
-   C. Authentication Failure
-   D. Encryption Failure

**Q4.** Why should an organization regularly review user permissions?

-   A. Increase administrators
-   B. Eliminate authentication
-   C. Identify unnecessary permissions
-   D. Disable all accounts

------------------------------------------------------------------------

## 📌 Module Progress

**Paper 3 → Module 2 → IAM**

-   Topic 3: Understand Authorization Models
-   Status: Notes completed

**Next Topic:** 4. Active Directory Fundamentals
