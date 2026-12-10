# Active Directory lab

Windows Server 2025 domain controller and Windows 11 client in an isolated training environment.

## Completed exercises
- Installed Active Directory Domain Services and created a lab domain.
- Joined a Windows 11 client after troubleshooting domain discovery (error 1355).
- Checked DNS LDAP SRV records, domain controller discovery and the computer secure channel.
- Verified successful domain sign-in and Kerberos ticket issuance.

## Verification commands
Run on the Windows client in PowerShell or Command Prompt as appropriate:
- `nltest /dsgetdc:<lab-domain>` — discover a domain controller.
- `Test-ComputerSecureChannel` (PowerShell) — expected result: True for a healthy channel.
- `whoami` — identify the signed-in account.
- `klist` — inspect Kerberos tickets.

## Evidence
Summary of completed lab work; original screenshots and logs have not yet been attached.
