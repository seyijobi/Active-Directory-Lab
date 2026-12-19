# Week 6 – Remote Windows session management

19 December 2026

## Issue and impact
A remote session query from the domain controller returned RPC error 1722 (0x6BA). The technician needed a way to inspect and end a disconnected lab user session.

## Investigation
- TCP 135 test to WIN11-01 succeeded; DNS resolved the client. RPC and Remote Desktop Services were running. The cause of the original remote RPC failure was not isolated.
- Local `quser` showed the fictional employee's disconnected session and the administrator's active session. The employee session was ended locally using its identified ID; the trainee reported success.
- `Test-WSMan` initially failed. The client network profile was DomainAuthenticated.

## Solution and verification
Enabled PowerShell remoting on the isolated client. Reviewed enabled WinRM firewall rules and restricted the active rule to Domain profile and the management server's lab IP; the Public rule had been disabled. `Test-WSMan` returned protocol details. From the server, `Invoke-Command -ComputerName WIN11-01 -Authentication Kerberos -ScriptBlock { hostname; quser }` returned the client hostname and the remaining administrator session. Remote enumeration verified. Remote sign-out retest: queried the fictional employee's active session ID 7 and administrator's disconnected session ID 3. Guided remote logoff targeted ID 7 using Invoke-Command with Kerberos. Final remote quser output showed only ID 3, verifying removal of the employee session. Raw logoff command output was not supplied; before and after session queries were supplied.

## Learning
A disconnected session can continue to exist. Identify the correct session, obtain authorisation, and confirm unsaved work is protected before ending it. In the workplace, a dedicated management workstation or approved remote support platform is preferable to routine management from a domain controller. Use narrowly scoped firewall rules. Assistance: guided; time not measured. Evidence retained privately.

## Graphical remote administration

An initial Remote Desktop Connection attempt failed. After guidance to inspect Remote Desktop settings, the trainee reported a successful remote sign-in. Screenshot showed `hostname` returned WIN11-01 and `whoami` returned the lab domain administrator account. The exact configuration change and RDP connection banner were not captured. Graphical sign-in reported and destination/account verified. In production, use a delegated administrator account and an approved access path. Guided exercise.