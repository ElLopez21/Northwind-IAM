# Phase 0: Lab Setup and "Before" Picture

[← Back to project overview](../../../tree/main)

**Goal:** build a believable, badly run company identity environment to fix in later phases.

<!--
  Before saving: hide your tenant domain, tenant ID and any passwords.
-->

## Problem

To practice fixing identity problems, I first created a fictional company called "Northwind". This phase builds that company and plants the problems that later phases will assess.

## What I did

### 1. Built the Entra ID environment

1. Signed up for a free Azure account with a dedicated lab email address
2. Used the tenant created at sign-up (the Default Directory) and renamed it **Northwind Lab**
3. Created a cloud-only admin account, `labadmin`, with the Global Administrator role
4. Registered Microsoft Authenticator for `labadmin` on my everyday phone, and did all further admin work as `labadmin` instead of my personal account

### 2. Created the users and groups

Created 11 users in one step with **Bulk create** from a CSV file, each with a department, job title and usage location of US.

| User        | Department  | Role in the story                             |
| ----------- | ----------- | --------------------------------------------- |
| Maria Chen  | IT          | IT Support Lead                               |
| Dev Patel   | Engineering | Software Engineer                             |
| James Ortiz | Finance     | Financial Analyst (moves to Sales in Phase 2) |
| Lisa Brooks | Finance     | "Left 3 months ago", account still active     |
| Tom Reyes   | Finance     | Finance Manager                               |
| Priya Shah  | HR          | HR Manager                                    |
| Nina Ward   | HR          | HR Generalist                                 |
| Amy Lin     | Sales       | Sales Rep                                     |
| Carlos Diaz | Sales       | Sales Manager                                 |
| Omar Haddad | Engineering | Engineering Manager                           |
| svc-backup  | IT          | Shared service account                        |

Created one security group per department: `SG-Finance`, `SG-HR`, `SG-Sales`, `SG-Engineering` and `SG-IT`.

<!--
     Capture: Entra ID → Users → Bulk operation results, showing the job succeeded
     (or the All users list showing the 11 users)
 -->

![Bulk create results](screenshots/bulk-create.png)

<!--
     Capture: Entra ID → Groups → All groups, showing the five SG- groups
 -->

![Department groups](screenshots/groups.png)

### 3. Planted the problems

| #   | Problem                                   | How I created it                                                        |
| --- | ----------------------------------------- | ----------------------------------------------------------------------- |
| 1   | Too many Global Administrators            | Gave Global Admin to Maria, Dev and James                               |
| 2   | Former employee still active              | Left Lisa Brooks enabled and in `SG-Finance`                            |
| 3   | Admin rights granted directly to a person | Gave Amy Lin (Sales) the User Administrator role                        |
| 4   | Wrong person controls a group             | Made James Ortiz (Finance) an owner of `SG-HR`                          |
| 5   | Over-privileged shared service account    | Gave `svc-backup` the User Administrator role, with no MFA and no owner |
| 6   | No MFA enforced                           | Turned off security defaults                                            |

<!--
     Capture: Entra ID → Roles & admins → Global Administrator → Assignments,
     showing Maria, Dev and James listed
 -->

- Global admins before cleanup
  ![Global Administrators before cleanup](screenshots/global-admins-before.png)

### 4. Set up ServiceNow

1. Requested a free ServiceNow Personal Developer Instance
2. Created a `Northwind IAM Lab` update set and made it current, so all configuration is tracked and can be moved to a new instance
3. Created an **Identity & Access** catalog category for the access request forms built in Phase 1

## Evidence

- **Every setup change is logged.** The Entra audit log records who made each change, to what, and when.

<!--
     Capture: Entra ID → Monitoring & health → Audit logs -->

![Audit log](screenshots/audit-log.png)

- **MFA is not enforced.** Security defaults are turned off, and no Conditional Access policy exists yet.

## Assume breach

### Question: which single stolen account would do the most damage?

**Answer:** Any of the three extra Global Admins (Maria, Dev or James). Each can control the whole tenant, none is required to use MFA, and James doesn't need admin rights at all. Actions taken from these accounts wouldn't be seen as misuse.

## Lessons learned

- **A free tier can't create a new workforce tenant.** Creating an extra Entra tenant now requires a paid license. The tenant created at Azure sign-up works for everything in this lab, so I renamed and used it.
- **Use a dedicated admin account.** My personal account was only a guest account that owned the tenant. Doing the work as a cloud-only `labadmin`separates admin accounts and keeps the audit logs clean.
- **Bulk create is strict.** The CSV upload needed the template's `version:v1.0` line, a value for every required column, and the sample row removed.
- **ServiceNow work needs a current update set.** Configuration is only captured if the update set is selected before building. Make sure the update set is the "Northwind IAM Lab", not "Global" for further configuration.

## Next

[Phase 1: Joiner, mover, leaver →](../../../tree/phase-1-jml)
