# Joiner, Mover, Leaver Process (Fictional Company)

This is a practice project using a made-up company. It does not describe any real organization.

## The company

Pluto and Clifford Vet Services. A veterinarian office that treats household and farm animals. The company has 100 employees.

## Roles and access

HR - Email, HR systems
IT - Email, IT systems
Vets - Email, practice management system

## Identity system

They operate using Microsoft services such as Microsoft Entra and M365. They identify using MFA. A user enters their username and password plus a second factor, ideally an authenticator app, since SMS codes are weaker. They must enter the correct code to finish logging in.

## Process overview

```mermaid
flowchart TD
  A[Manager submits ticket] --> B{Ticket type}
  B -->|Joiner| J1[Account created, disabled]
  J1 --> J2[HR systems updated]
  J2 --> J3[Start date: account enabled, forced password change]
  J3 --> J4[MFA setup]
  J4 --> Z[Ticket closed, evidence saved]
  B -->|Mover| M1[Both managers submit tickets]
  M1 --> M2[Effective date: new access added, old access removed]
  M2 --> Z
  B -->|Leaver| L1[Access team sets due date and scope]
  L1 --> L2{Immediate?}
  L2 -->|Yes| L3[Disable sign-in, revoke sessions within 1 hour]
  L2 -->|No| L4[Disable at end of last day]
  L3 --> L5[Cleanup in phases]
  L4 --> L5
  L5 --> Z
```

## Joiner process

Managers will submit a ticket filling out a Joiner template with the employee's info. Upon hire a joiner will have their start date 2 weeks from when they've accepted the job offer. In those 2 weeks the employee account will be created giving access to email, their respective resources based on their role, and they will be added to the list of people that will need to setup MFA on their start date. If the employee is a re-hire then access needs to be re-approved, not automatically restored.

In that 2 week window HR systems will also be updated with employee information and job role. The 2 week hold will provide sufficient time to setup the employee account properly. If more information is needed from the hiring manager the team will reach out to them.

The account is created early but it will be kept disabled until the start date (or a few days before), and force a password change at first login. On the employee's first day, they will be asked to setup MFA after successfully logging into their email for the first time with a temporary password. Once MFA is setup they should have access to their respective resources.

## Mover process

The mover process will be similar to joiner. When the employee has accepted the move then the managers will submit tickets. The current manager will address the leave, the effective date, and what access should or should not be removed. The new manager will address the new move/hire date for the department and will mention needed access. When the employee is moved to another department their start date will be 2 weeks from the day they accepted the move. New access is added on the effective start date, and old access is removed on the effective date unless a short handover period is approved. HR systems will be updated to reflect the new job role and other information if needed.

## Leaver process

Managers will submit a ticket filling out a Leaver template with the employee’s info. The access management team will view the ticket and add a due date for when the work should start and up to how much access should be removed by said date. Immediate terminations disable sign-in and revoke sessions right away; planned departures are disabled at the end of the last day. After sign-in is disabled, the remaining access is removed in stages, and the account is deleted after a retention period. Some of the leaver’s files or mailbox may be kept for their manager. Managers will be contacted if more information is needed and when the ticket has finally been resolved.

## Controls and evidence

- Policies must address how and when managers should submit tickets.
- The access management team should have an SLA for on-boarding and off-boarding. An immediate termination can be started before HR updates the record, with HR confirmation to follow. Immediate termination will be done within 1 hour of the ticket and planned leavers will be disabled end of day. Joiners should be ready 3 days before their start date.
- Everything will be tracked through a ticketing system. Notes, updates, completion checklists, and communications are saved there.
- Quarterly access reviews will be done to make sure all employees have just enough access for their job role and not more. The reviews also check the status and access of current and past employees.

## Risks

- If a joiner resigns immediately, or poses a risk, their access must be removed right away. If the manager doesn't mark the ticket urgent, it could be missed.
- If managers overuse the "urgent" status of the ticket then the team could suffer fatigue and possibly miss an actual urgent ticket.
- If tickets are not properly filled out or not submitted according to the agreed upon SLA then the ticket could be missed or take longer to do at any stage of the joiner/mover/leaver process.
- Managers must also keep track of their tickets if they still need to be addressed or if say an employee changes their mind about leaving. If an employee changes their mind then access must remain for business continuity.

## AI Tools and Agents

- Joiner (request and approval): an AI tool or agent gets access only after a request is made and the appointed owner approves it. There must always be a person named responsible to better control and limit the agent's access to information.
- Least privilege: the AI tools follow the principle of Least Privilege. It will only have access to data and actions it needs in order to do its job. It will have limited privileges to prevent accidental deletions, overwrites, or exposure of sensitive information to non-company approved parties.
- Logging and review: like a regular user in the company its actions will be logged and reviewed on a schedule. This will help make sure to keep track of incidents, behavior, and to review what access the tool has.
- Leaver (removal): when it has been decided that the tool will be retired, then a clear plan will be executed making sure all of the tool's access and credentials are disabled and removed. Any related data is kept or deleted according to the retention period.



| Risk                                                                             | Control                                                                                                                                      | Evidence                                                   |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| 1. Urgent termination missed                                                     | A separate "immediate termination" ticket type that alerts the access management team, with a 1-hour SLA                                     | Ticket timestamps showing when it was opened and completed |
| 2. "Urgent" overused                                                             | A policy defining when "urgent" may be used, reviewed by a designated approver                                                               | Monthly count of urgent tickets per manager                |
| 3. Incomplete or late tickets                                                    | Ticket templates with required fields, plus a submission policy with deadlines                                                               | Completed template fields, ticket history                  |
| 4. Open tickets not tracked, or access changed by mistake after a change of mind | Managers review their open tickets and close or update them when plans change; the quarterly access review checks current and past employees | Quarterly review sign-off, closed-ticket notes             |
| 5. An AI agent has more access than it needs                                     | Approval by named owner, least privilege, an expiration date, and scheduled, access reviews                                                                      | Approval record, access review sign-off, logs              |
| 6. Sign-in without MFA, or a lost-device reset is abused                         | MFA is required at first login, and device resets need identity verification and approval                                                    | MFA enrollment report, reset and exception tickets         |

## MFA Policy

- **Purpose and scope:** MFA is required so that only members of the organization can access internal systems and data. It applies to all employees and contractors and is set up when they join. AI tools that are allowed to sign in are verified at the time of creation, are tied to a named owner, and use a non-interactive credential that the owner approves. This policy supports the access controls used throughout this project, including least privilege.
- **Approved methods:** A password alone is not enough. Users sign in with an approved authenticator app (for example, Microsoft Authenticator) or a passkey as the second factor. SMS messages are not allowed because they are the weakest form of verification.
- **Lost or replaced device:** Employees must immediately inform their manager and create a ticket. The IT department removes that device's MFA registration. The user must verify their identity and enroll a new device before access is restored.
- **Exceptions:** If a user is unable to use MFA, the access management team and the user's manager must approve an exception. Each exception has an end date. The access team checks in with the user quarterly to see if the exception can end or needs to be extended, and reminds them why MFA protects the organization.
- **Leavers and movers:** When a user leaves the organization, their MFA methods are removed when the account is disabled. When a user moves departments, their methods are re-checked for accuracy and updated if needed.
- **Evidence:** A report can confirm each user's MFA enrollment and the methods used. When a user leaves, the same report confirms they are no longer enrolled. Tickets keep track of resets, lost or replaced devices, and exceptions. The access management team uses the tickets and reports in quarterly access reviews to make sure the users who need access are set up properly and those who don't have been removed.

## NIST CSF 2.0 mapping

This mapping is part of a fictional exercise. The company, tickets and controls are made up.

| Control | CSF Function | CSF Category (ID) | Evidence (planned) |
| --- | --- | --- | --- |
| A separate "immediate termination" ticket type that alerts the access management team, with a 1-hour SLA | Protect, Govern | PR.AA, GV.PO | Ticket timestamps showing when it was opened and completed |
| A policy defining when "urgent" may be used, reviewed by a designated approver | Govern | GV.PO, GV.OV | Monthly count of urgent tickets per manager |
| Ticket templates with required fields, plus a submission policy with deadlines | Govern | GV.PO | Completed template fields, ticket history |
| Managers review their open tickets and close or update them when plans change; the quarterly access review checks current and past employees | Protect | PR.AA | Quarterly review sign-off, closed-ticket notes |
| Approval by named owner, least privilege, an expiration date, and scheduled access reviews | Protect | PR.AA | Approval record, access review sign-off, access review sheet with approver and date |
| MFA is required at first login, and device resets need identity verification and approval | Protect | PR.AA | MFA enrollment report, reset and exception tickets |

**Gaps:** There are no controls under Identify, Detect, Respond or Recover. The risk register also lists gaps for mover access (R5), external AI tools (R8, PR.DS) and security training (R11, PR.AT).

**Note on evidence:** Evidence is described, not yet included in this repository. Samples are planned.

See the [risk register](RISK_REGISTER.md) for 11 scored risks and how each links to the controls above.
