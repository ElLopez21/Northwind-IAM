# Northwind: IAM Lab

A hands-on Identity and Access Management lab built with **Microsoft Entra ID**, **Microsoft Intune** and **ServiceNow**.

Northwind is a fictional company with a messy identity setup: too many Global Admins, former employees with active accounts, no MFA, and access granted to individuals instead of groups. This lab fixes it one phase at a time, with every change going through a ServiceNow ticket and verified in the Entra logs.

> All users, data and company details are fictional.

## How to navigate this repo

Each phase lives on its own branch with its own write-up. **Click a phase below to open its branch and read its README.**

| Phase                               | Topic                                                             | Status          |
| ----------------------------------- | ----------------------------------------------------------------- | --------------- |
| [Phase 0](../../tree/phase-0-setup) | Lab setup: build the tenant, users, groups and plant the problems | Complete        |
| [Phase 1](../../tree/phase-1-jml)   | Joiner, mover, leaver (JML) lifecycle with ServiceNow tickets     | Complete        |
| To be continued                     | To be continued                                                   | To be continued |

To switch branches yourself: use the **branch dropdown** at the top left of this page (it says `main`), or open the **Branches** page.

## What each phase write-up contains

- **Problem:** what was wrong at Northwind and why it matters
- **What I did:** the steps, tied to ServiceNow ticket numbers
- **Evidence:** before and after screenshots and audit log entries
- **Assume breach:** how the change limits damage if an account is stolen
- **Lessons learned:** what broke, what surprised me, what I'd do differently

## Lab environment

| Component                       | Used for                                                       |
| ------------------------------- | -------------------------------------------------------------- |
| Microsoft Entra ID              | Users, groups, roles, Conditional Access, PIM, access reviews  |
| Microsoft Intune                | Device enrollment and compliance (Windows 11 VM in VirtualBox) |
| ServiceNow (developer instance) | Catalog items and tickets for every access change              |
| Microsoft Authenticator         | MFA testing on a separate test phone                           |

## The starting problems, and where each is fixed

| Problem at Northwind                                  | Fixed in              |
| ----------------------------------------------------- | --------------------- |
| Former employee's account still active                | Phase 1               |
| Access granted to individuals, not groups             | Phase 2               |
| Too many Global Administrators                        | Phase 2, then Phase 5 |
| MFA not enforced                                      | Phase 3               |
| Shared service account with a never-expiring password | Phase 5               |
| No regular review of who has access                   | Phase 6               |

## Skills demonstrated

Identity lifecycle (JML) · RBAC and least privilege · Conditional Access · Zero Trust · device compliance · privileged access management (PIM) · identity governance (IGA) · ITSM ticketing in ServiceNow · log investigation
