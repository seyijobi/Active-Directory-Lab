# Active Directory Lab

Windows domain administration practice using a Windows Server lab and a Windows 11 client.

## Completed exercise
Created or managed a lab user and checked membership of the LabHelpdesk security group. On the domain-joined client, `whoami` returned the lab domain identity and `whoami /groups` showed LabHelpdesk as an enabled group.

## GUI procedure
1. On the domain controller, open Server Manager > Tools > Active Directory Users and Computers.
2. Locate the lab user and open Properties > Member Of.
3. Inspect the security group membership.
4. Sign in on the client and verify the identity and group membership.

## Concepts
A user represents an account, a computer represents a domain device, and a security group is used to assign permissions collectively.

## Week 6 – GUI onboarding

- [Helpdesk group membership and troubleshooting case study](02-active-directory/week-06-helpdesk-onboarding.md) (18 December 2026, directory membership verified with guidance).

- [Password reset and client sign-in](02-active-directory/week-06-password-reset.md) (18–19 December 2026, guided).

- [Account recovery and lockout policy](02-active-directory/week-06-account-recovery.md) (19 December 2026, sign-in recovery verified).

- [Remote Windows session management](02-active-directory/week-06-remote-session-management.md) (19 December 2026, remote query verified).

- [Employee offboarding and sign-in denial](02-active-directory/week-06-offboarding.md) (19 December 2026, guided).

- [Week 6 journal and assessment](10-weekly-journal/week-06.md).

## Week 7 – Group Policy and permissions

- [Finance drive mapping policy inspection](03-group-policy/week-07-finance-drive.md) (existing configuration verified, client testing pending).

- [HR direct permission investigation and revocation](04-troubleshooting-case-studies/week-07-hr-direct-permission.md) (guided, access denial verified).

- [Automatic HR drive mapping and Group Policy verification](03-group-policy/week-07-hr-drive-mapping.md) (guided, applied policy and mapped drive verified).

- [Missing HR drive troubleshooting case](04-troubleshooting-case-studies/week-07-missing-hr-drive.md) · [Week 7 ticket log](05-ticket-log/week-07-ticket-log.md).

- [Company policy share and read-only permissions](03-group-policy/week-07-read-only-share.md) (guided, ACL verified and user-reported access tests).

- [Week 7 journal and assessment](10-weekly-journal/week-07.md) (88% knowledge assessment, practical gate met with guidance).

## Further practice
Group Policy deployment, delegated password resets and access troubleshooting. These are learning objectives, not claimed completed results.
