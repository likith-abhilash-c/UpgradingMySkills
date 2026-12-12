# Phase 01 · Lesson 01 — Introduction to Identity and Access Management (IAM)

[Course map](../00-Start-Here.md) · [Level guide](00-Level-Guide.md) · [Next lesson](IAM-Phase-01-Lesson-02-HTTP-HTTPS-and-trust-boundaries.md)

**Course** — IAM & Application Security · From Fundamentals to Enterprise Architecture  
**Phase** — IAM & Security Fundamentals  
**Level** — Beginner · **Study time** — 2–3 hours · **Interview priority** — High  
**Prerequisites** — None · **Practice** — Architecture and access design, no coding required  
**Status** — In progress

Study this lesson from three perspectives. As a developer, explain where the application checks access. As an architect, explain which systems trust each other. As an interview candidate, connect both to a project you know.

## 1. Study guide

| Part | Suggested time | What to do |
|---|---:|---|
| Concepts and architecture | 35 min | Read sections 2–12 and redraw the sign-in flow from memory. |
| Documentation | 45–60 min | Complete the three required readings in section 13. |
| Interview practice | 25 min | Answer the questions aloud before checking the sample answers. |
| Design assignment | 30 min | Complete the access matrix and sketch the architecture. |
| Self-assessment | 15 min | Answer the 20 questions without your notes. |

## 2. Learning objectives

By the end of this lesson, you should be able to explain:

- What IAM is, why organizations need it and which problems it solves.
- How a person, digital identity, user and account relate to each other.
- How identification, authentication, authorization and accounting differ.
- What an identity provider, identity store and application each do.
- How an enterprise application decides whether to release a protected record.
- How access changes when an employee joins, moves or leaves.
- How workforce, customer and machine identities differ.

## 3. Synopsis — What is IAM?

**Identity and Access Management (IAM)** is the set of policies, processes and technologies an organization uses to manage digital identities and control access to applications, services, systems and data throughout each identity’s lifecycle.

A useful way to remember the goal is to ask **who needs to do what, to which resource, under what conditions and for how long?**

### Your first day at a company

1. HR creates your employee record.
2. IT creates your corporate account.
3. You receive a corporate email address.
4. You set up sign-in credentials and multifactor authentication (MFA).
5. You gain access to Microsoft Teams.
6. You receive access to your team’s Git repositories.
7. You receive access to the applications your project uses.
8. Your account cannot open confidential payroll reports.
9. The organization records relevant access events for auditing.
10. When you leave, the organization revokes your access.

IAM work begins before your first login and continues through offboarding.

## 4. Why organizations need IAM

Imagine 10,000 employees, 3,000 contractors, 50 departments, 200 applications and thousands of services across several clouds. If each application maintains independent credentials, a single employee departure may require many separate account changes.

### Independent application accounts

~~~text
                       Employee
                 /        |        \
           HR portal     CRM      Finance app
               |          |           |
           User DB 1   User DB 2   User DB 3
               |          |           |
           Password 1  Password 2  Password 3
~~~

Common problems include password reuse, duplicate accounts, inconsistent policies, slow onboarding, orphaned accounts, excessive permissions and fragmented audit records.

### Centralized authentication

~~~text
                     Employee
                         |
                     Sign-in
                         v
               Identity provider <----> Identity directory
               Authentication, MFA      Users, groups, status
                         |
             Trusted identity information
               /         |          \
          HR portal     CRM       Finance app
              |          |             |
          HR rules    CRM rules    Finance rules
~~~

Centralized authentication can simplify sign-in, onboarding, offboarding, monitoring and policy enforcement. It can also enable Single Sign-On (SSO), where one sign-in supports access to multiple applications.

**Interview takeaway:** Applications can trust the same identity provider while enforcing different business rules. Signing in successfully tells the HR portal who you are. The portal still needs to decide which payslip you may read.

## 5. Fundamental terminology

| Term | Meaning | Example |
|---|---|---|
| Digital identity | A system’s representation of a person, application, service or device | Employee USR-1001 |
| User | Usually a person interacting with a system | An employee opening the HR portal |
| Account | A record through which an identity interacts with a particular system | Corporate or GitHub account |
| Identifier | A value used to distinguish an identity within a given context | Employee ID or username |
| Credential | Information or a mechanism used to establish control of an account | Password or passkey |
| Resource | Something whose access must be controlled | Payslip, API, file or database |
| Action | An operation someone wants to perform | Read, update or approve |
| Permission | An allowed operation on a resource | employee.update |
| Role | A named collection of permissions associated with a responsibility | HR Manager |
| Group | A collection of identities managed together | Project Alpha members |
| Principal | An entity a security system recognizes when deciding access | User, service account or application |
| Claim | A statement an issuer makes about a subject | Department is Engineering |

One person may have a corporate account, a GitHub account and an HR portal account. A username identifies the claimed account. A password helps demonstrate control of it.

### Example identity record

~~~json
{
  "id": "USR-1001",
  "name": "Likith",
  "email": "likith@example.com",
  "department": "Engineering",
  "designation": "Software Engineer",
  "status": "Active"
}
~~~

### Example role and permissions

~~~text
HR Manager
  ├── employee.read
  ├── employee.create
  ├── employee.update
  └── salary.view
~~~

A group describes membership. A role describes a responsibility and its permissions. A system may grant a role to a group.

### Example claims

~~~json
{
  "sub": "USR-1001",
  "department": "Engineering",
  "role": "Developer"
}
~~~

Here, **sub** identifies the subject in the issuer’s context. An application must validate the source and intended use of identity information before relying on it. A user-supplied role field alone proves nothing.

## 6. Six functional areas of IAM

| Area | Question | Example |
|---|---|---|
| Identity management | Who exists in the system? | Maintain an employee record |
| Authentication | Who has signed in? | Verify a passkey |
| Authorization | What may this identity do? | Allow a manager to approve team leave |
| Provisioning | How is access added or removed? | Create or disable a downstream account |
| Governance | Is this access still justified? | Conduct a quarterly access review |
| Auditing | What happened and did it follow policy? | Review an administrator’s actions |

These areas overlap. For example, a manager’s access review can trigger removal of a permission through a provisioning workflow.

## 7. Identification, authentication, authorization and accounting

Follow one employee’s request to read a payslip.

| Stage | Question | Example | Result |
|---|---|---|---|
| Identification | Who do you claim to be? | Enter likith@example.com | Claimed account |
| Authentication (AuthN) | Can you demonstrate control of the account? | Complete password and MFA checks | Verified sign-in |
| Authorization (AuthZ) | May you perform this action on this record? | Compare the employee ID with the payslip owner | Allow or deny |
| Accounting | What happened? | Record the access decision | Activity record |

The traditional **AAA** model groups authentication, authorization and accounting. Auditing examines those records to establish what happened and whether policies were followed.

### Example audit event

~~~text
Time       2026-12-12T10:30:00Z
Principal  USR-1001
Action     VIEW_PAYSLIP
Resource   PAYSLIP-2045
Decision   ALLOWED
~~~

Record enough context to investigate the decision. Keep passwords, raw session tokens and payslip contents out of the log.

**Remember:** Authentication can succeed while authorization fails. An employee can sign in and still be denied access to a colleague’s payslip.

## 8. Major components of an IAM architecture

| Component | Responsibility | Examples |
|---|---|---|
| Identity provider (IdP) | Authenticates identities and communicates trusted results to applications | Microsoft Entra ID, Keycloak, Auth0, Okta |
| Identity store | Holds identity attributes, account status, memberships and sometimes credential verification data | Active Directory, LDAP directory, user database |
| Service provider (SP) | Relies on an IdP to authenticate users | HR portal or enterprise SaaS application |
| Policy engine | Evaluates rules and returns an access decision | Department and role checks |
| Protected resource | Holds or exposes the data or operation being accessed | Payroll API or payslip |
| Audit system | Collects and supports review of security events | Centralized event logs |

**Terminology:** Service Provider is common in SAML. OpenID Connect uses Relying Party for the application. An IdP and a directory may be parts of one product.

### Example access policy

~~~text
Allow access to the finance dashboard only when
  the account is active
  AND the department is Finance
  AND the role is Manager.
Otherwise deny access.
~~~

The policy engine decides. The application or API enforces the decision before releasing data.

## 9. How enterprise sign-in works internally

This conceptual flow assumes a browser-based HR portal using a corporate IdP. Protocol-specific messages and validation steps vary.

~~~text
Employee / Browser     HR Portal             IdP            Directory
       |                   |                  |                 |
       |--- Open portal -->|                  |                 |
       |<-- Redirect ------|                  |                 |
       |--- Sign in ------------------------->|                 |
       |                   |                  |-- Check user -->|
       |                   |                  |<-- Status ------|
       |<-- MFA challenge --------------------|                 |
       |--- Complete MFA -------------------->|                 |
       |<-- Return to portal with result -----|                 |
       |--- Deliver result>|                  |                 |
       |                   | Validate result  |                 |
       |                   | Start session    |                 |
       |--- Get payslip -->|                  |                 |
       |                   | Check ownership  |                 |
       |                   | Log decision     |                 |
       |<-- Data or denial-|                  |                 |
~~~

1. The employee opens the HR portal.
2. The portal finds no valid authenticated session.
3. The portal redirects the browser to the corporate IdP.
4. The IdP authenticates the employee, consulting its identity store as needed.
5. The employee completes additional factors if policy requires them.
6. The IdP returns a protocol-specific authentication response through the browser.
7. The portal validates the result, including any required communication with the IdP.
8. The portal establishes an authenticated session.
9. The browser requests a specific payslip.
10. The backend checks the requested action and record against the employee’s permissions and ownership.
11. The portal returns data or denies access and records the decision.

**Key distinction:** A session lets the portal recognize the employee across requests. Each protected operation still requires an authorization decision. Checking access only when rendering the dashboard leaves other routes unprotected.

## 10. Identity lifecycle management

The **Joiner, Mover, Leaver (JML)** model links employment changes to access changes.

| Stage | Trigger | Actions |
|---|---|---|
| Joiner | Developer joins | Create the identity, activate the account and grant email, Teams, development, repository and project access |
| Mover | Developer becomes a manager | Review current permissions, remove obsolete access and add appropriate approval rights |
| Leaver | Employee resigns | Disable sign-in, revoke applicable sessions and tokens, remove memberships, deprovision accounts, transfer ownership and preserve required records |

**Privilege creep** occurs when people accumulate access they no longer need. A Finance employee who transfers to Engineering but retains confidential financial reporting access is a typical example. Review existing grants during transfers and periodically afterward.

**Offboarding detail:** Disabling the central account may prevent new sign-ins while an application session remains active. Verify that downstream systems have removed access and handled existing sessions.

## 11. Types of IAM

| Category | Purpose | Example |
|---|---|---|
| Workforce IAM | Manage employees | Employee signs in to corporate Outlook |
| Customer IAM (CIAM) | Manage customer identities | Shopper signs in to an online store |
| Business-to-business (B2B) IAM | Manage partners and vendors | Consultant accesses a project portal |
| Privileged Access Management (PAM) | Control powerful administrative access | Database administrator requests temporary elevation |
| Identity Governance and Administration (IGA) | Oversee access and its lifecycle | Manager reviews team access |
| Workload IAM | Manage applications and automated processes | Microservice accesses cloud storage |

These categories can overlap. A workforce administrator can also be subject to privileged access controls and governance reviews.

## 12. Essential security principles

| Principle | Meaning | Practical example |
|---|---|---|
| Least privilege | Grant only necessary access for the required time | Give a contractor access to one project until the contract ends |
| Deny by default | Require an explicit reason to allow access | Reject an operation with no matching allow rule |
| Separation of duties | Split sensitive responsibilities | Require a second person to approve a payment |
| Defense in depth | Combine complementary controls | Use MFA, backend access checks and monitoring |
| Need to know | Limit information to people who require it | Hide salary data from unrelated teams |
| Accountability | Make actions traceable to responsible identities | Record who approved an access request |
| Secure by default | Start with restrictive settings | Create a new account without administrative rights |

For a payment workflow, employee A creates a payment request, employee B approves it, and the system processes it. The approval rule must prevent the creator from approving the same request, even if that person holds both roles.

## 13. Documentation to read

Read the selected sections in order. Use the questions to check what you understood.

### 1. [Microsoft Security — What is IAM?](https://www.microsoft.com/en-us/security/business/security-101/what-is-identity-access-management-iam)

**Required · 15–20 minutes**

Focus on what IAM does, how it works, why organizations need it, its benefits and the technologies involved.

**Reading check:** Why does a company need IAM if each application already has a login page?

### 2. [Microsoft Learn — Authentication vs. authorization](https://learn.microsoft.com/en-us/entra/identity-platform/authentication-vs-authorization)

**Required · 10–15 minutes**

Read the sections on authentication, authorization and multifactor authentication. Leave detailed protocol implementation for a later lesson.

**Reading check:** Can a user complete MFA and still be denied a resource? Give an example.

### 3. [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

**Required · 20–25 minutes**

Focus on least privilege, denying by default, checking permissions on every request, choosing where to enforce checks, logging and testing authorization.

**Reading check:** Why must an API verify permissions even when the UI hides a restricted button?

### 4. [Microsoft Learn — Microsoft identity platform glossary](https://learn.microsoft.com/en-us/entra/identity-platform/developer-glossary)

**Recommended · 15–20 minutes**

Use this as a lookup reference for identity providers, applications, claims, tenants, directories and service principals. Write one sentence in your own words for each unfamiliar term.

### Reading checklist

- [ ] Microsoft IAM overview
- [ ] Microsoft authentication and authorization
- [ ] OWASP authorization guidance
- [ ] Microsoft identity terminology

## 14. Interview questions and sample answers

Try each answer aloud before reading the example.

### 1. What is IAM? · Basic

IAM is the set of policies, processes and technologies an organization uses to manage identities and control access to resources. It covers account creation, authentication, authorization, access reviews and deprovisioning. For example, when an engineer moves teams, IAM processes should remove obsolete access and grant the access needed for the new role.

### 2. How do authentication and authorization differ? · Basic

Authentication verifies the identity signing in. Authorization determines which actions that identity may perform on a resource. My corporate sign-in authenticates me. The HR portal checks whether I may read the particular payslip I requested.

### 3. Can authentication succeed while authorization fails? · Basic

Yes. An employee can sign in successfully and still lack permission to open the administration dashboard.

### 4. How does an IdP differ from an identity store? · Intermediate

An identity store maintains identity information. An IdP authenticates users and communicates trusted identity information to applications. The IdP may consult a directory, and one platform can provide both functions.

### 5. Does IAM cover more than login and logout? · Basic

Yes. It also covers provisioning, credential management, permissions, access reviews, auditing and deprovisioning throughout the identity lifecycle.

### 6. How does a role differ from a permission? · Basic

A permission represents an allowed operation. A role collects permissions associated with a responsibility. For example, the HR Manager role might include employee.update.

### 7. How would you handle an employee leaving? · Intermediate

I would start the offboarding workflow, disable sign-in, revoke applicable sessions and tokens, remove group and application access, transfer resource ownership and preserve required records. I would verify that downstream applications completed access removal.

### 8. What is least privilege? · Basic

Give an identity only the access needed for its responsibilities and only for the time required. For example, a contractor’s access should be limited to the contracted project and expire when the engagement ends.

### 9. Can a microservice have an identity? · Intermediate

Yes. A workload identity allows a service to authenticate and access resources without a human user. Examples include service accounts, service principals and managed identities.

### 10. If a company uses Microsoft Entra ID, does its application still need authorization logic? · Intermediate

Yes. Entra ID can authenticate a user and supply trusted identity information, including roles. The application must enforce its business rules. An Employee role alone cannot establish whether the requested payslip belongs to that employee.

## 15. Scenario-based interview practice

For each scenario, explain the problem, its impact, your proposed control and how you would verify the result.

### Scenario 1 — Fifty independent login systems

Every application has its own user database and passwords.

- What problems do you foresee?
- What architecture would you recommend?
- How would you simplify offboarding?

### Scenario 2 — Department transfer

An employee changes departments and retains confidential documents from the former department.

- What is this problem called?
- Which lifecycle stage failed?
- How would you prevent it?

### Scenario 3 — Another employee’s payslip

A signed-in employee can view a colleague’s payslip without a business reason.

- Is this an authentication or authorization failure?
- Where should the access check happen?
- What information should the application evaluate?

### Scenario 4 — Hidden delete button

The frontend hides Delete Employee from ordinary users. The backend API performs no permission check.

- Is the application secure?
- What design mistake caused the issue?
- Where should the authorization rule be enforced?

### Scenario 5 — Access after offboarding

An employee’s corporate identity is disabled, but an existing application session still works.

- Why might this happen?
- Is disabling the identity sufficient?
- Which additional controls should the architecture include?

## 16. Hands-on assignment — Design IAM for TechNova Solutions

Design an employee management system for 1,000 employees, 50 managers, 10 HR staff, five system administrators and external contractors. It supports employee profiles, payroll, leave, attendance, project management and user administration. No code is required.

### Task 1 — Identify principals

List the people, services and automated jobs that need access. For each, name a resource and an action it requires.

| Principal | Resource | Required action | Business reason |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### Task 2 — Complete the authorization matrix

Use **Allow**, **Deny**, **Own** or **Team**. Own means the individual’s own records. Team means records within an authorized reporting relationship. Explain any exceptions or assumptions. Consider whether system administration requires salary access.

| Action | Employee | Manager | HR | Admin |
|---|---|---|---|---|
| View profile | | | | |
| Update profile | | | | |
| View salary | | | | |
| Apply for leave | | | | |
| Approve leave | | | | |
| Create employee | | | | |
| Disable employee | | | | |
| Assign roles | | | | |
| View audit logs | | | | |

### Task 3 — Design the lifecycle

For each event, identify what should be granted, removed, retained and verified.

1. A new employee joins.
2. An employee is promoted to manager.
3. An employee moves from Engineering to Finance.
4. A contractor’s agreement expires.
5. An employee resigns.

### Task 4 — Draw the architecture

Include the employee, application, IdP, identity store, authorization component, application database and audit logging system. Label the arrows. Mark where authentication happens and where the payslip access decision is enforced.

Use paper, a text diagram or a diagramming tool. Walk through one allowed request and one denied request.

## 17. Closed-book knowledge assessment

### Fundamentals

1. What is IAM?
2. Why is IAM required?
3. What is a digital identity?
4. Can one person have multiple accounts?
5. What is a credential?
6. What is a principal?
7. What is a protected resource?
8. What is a claim?

### Conceptual understanding

9. How do identification and authentication differ?
10. How do authentication and authorization differ?
11. What is the AAA model?
12. What is the difference between a group and a role?
13. What is an Identity Provider?
14. What is an Identity Store?
15. What is provisioning?

### Enterprise understanding

16. What is the JML lifecycle?
17. What is privilege creep?
18. How do workforce IAM and CIAM differ?
19. Why do machine identities exist?
20. Why should authorization be enforced on the backend?

**Suggested benchmark:** Answer at least 16 out of 20 confidently, including question 10. For each missed question, revisit its section and give a new example.

**Score:** ____ / 20  
**Questions to revisit:** ______________________________

## 18. Preparing for your first company switch

Practice explaining your own project at three levels.

| Time | What to cover |
|---|---|
| 30 seconds | Give a direct definition and one example. |
| 2 minutes | Explain the mechanism and connect it to your application. |
| 5 minutes | Draw the architecture, explain trade-offs and discuss one failure case. |

### Reconstruct your project’s sign-in flow

- How did people sign in to your application?
- Where were accounts maintained?
- Did the application rely on a centralized IdP?
- Who managed roles and permissions?
- How did the backend determine the current user?
- How were employees onboarded and offboarded?
- Did the application support SSO?
- Which checks happened in the frontend and which happened in the backend?
- How were authentication failures logged?

### Prepare an honest project answer

> In my project, users signed in through ____. The backend identified the current user by ____. Before returning a protected record, it checked ____. My contribution was ____. The team responsible for ____ handled ____. One improvement I would recommend is ____ because ____.

Distinguish what you personally implemented, what your team owned and what you learned by studying the architecture. If you cannot verify a detail, explain what you know and how you would confirm the rest. Keep company credentials and confidential details out of your notes.

## 19. Completion checklist

- [ ] Explain IAM and why an organization needs it.
- [ ] Define the fundamental identity terms.
- [ ] Explain the six functional areas.
- [ ] Distinguish identification, AuthN, AuthZ and accounting.
- [ ] Draw the enterprise sign-in flow from memory.
- [ ] Explain the Joiner, Mover and Leaver lifecycle.
- [ ] Distinguish workforce, customer and workload identities.
- [ ] Explain the security principles with examples.
- [ ] Complete the three required readings.
- [ ] Practice all ten interview answers aloud.
- [ ] Attempt the five interview scenarios.
- [ ] Complete the TechNova design assignment.
- [ ] Complete the self-assessment.
- [ ] Prepare an example from your first company.

## Learning progress

**Current position** — Phase 01, Lesson 01 · In progress · 0 of 12 phases completed

Stay on this lesson for questions, revision and mock interviews. To move forward, send the following exact prompt in the learning chat.

> I am done with the current step and completed understanding it, please proceed to next step
