# Week 6 – Account lockout policy and sign-in recovery

19 December 2026

## Issue and impact
Simulated failed sign-in attempts for a fictional employee. Access to the Windows 11 session was interrupted.

## Investigation
In Group Policy Management, inspected Default Domain Policy > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy. Initial threshold was zero and duration/reset interval were undefined. Configured threshold 5, duration 15 minutes and reset interval 15 minutes. Administrator account lockout also displayed Enabled. A policy backup was advised but not evidenced. Ran `gpupdate /force` on the domain controller; computer and user policy refresh both succeeded.

On the client, Windows displayed Invalid credentials, delaying next attempt. This demonstrates failed authentication and a delay. No explicit locked-account message or domain controller lockout event was captured, so actual lockout was not independently verified.

## Recovery
1. Opened the fictional employee's account properties in ADUC.
2. Selected Unlock account; screenshot showed the checkbox selected and password change at next logon enabled.
3. Applied the change as instructed and reported a password reset.
4. Signed in on the client and completed the password change prompt, as reported.

## Verification
Final screenshot shows the employee's Windows desktop and account name. Sign-in recovery verified; whether the account was locked and whether unlocking alone resolved the issue remain unconfirmed.

## Prevention and learning
Check the exact sign-in error and account status before choosing a reset or unlock. The domain controller Security log can be checked for lockout event 4740. Investigate stale credentials if lockouts recur. Use approved identity verification before changing accounts. Changes to domain-wide policy require approval and a rollback plan in production.

Assistance: guided. Time taken: not measured. Before/after screenshots retained privately.

## Follow-up log investigation

SRV-DC01 Security log filter 4740 returned zero events; 4625 returned 70 historical failures. Latest inspected event identified a local client account, NTLM network logon, status 0xC000006D and substatus 0xC0000064. It was unrelated to the simulated employee incident. The trainee reported no matching employee entry in client 4625 or server 4771/4776 searches. Effective lockout policy and auditing require further verification. No lockout incident claimed.

## Effective policy and audit correction

`Get-ADDefaultDomainPasswordPolicy` verified threshold 5, duration 15 minutes and observation window 15 minutes. `auditpol /get /category:*` showed Credential Validation and Kerberos Authentication Service were Success only, limiting failed-authentication evidence. Enabled Success and Failure for both in Default Domain Controllers Policy > Advanced Audit Policy Configuration > Account Logon. After refresh, effective audit output showed both enabled but Kerberos Service Ticket Operations changed from Success to No Auditing. Restored Success for this subcategory and verified the final Account Logon output matched the intended settings. Guided work; full audit categories and a new lockout event remain to be verified.

## Full audit baseline restoration

The complete effective audit listing revealed 14 other previously enabled subcategories had been disabled when the advanced audit GPO was introduced. Restored the original Success or Success and Failure settings across System, Logon/Logoff, Policy Change, Account Management and DS Access in the same GPO. After refresh, compared the complete audit listing to the initial baseline. All original settings matched, with only the intended additional failure auditing for Kerberos Authentication Service and Credential Validation. Guided configuration and verification; lockout retest pending. Lesson: capture and compare the whole effective policy before and after changes.

## Retest – confirmed lockout

After audit restoration, the domain controller recorded event 4740 at 11:44:45 UTC and later event 4771 at 11:45:00 UTC on 19 December. Both identified the fictional employee. Event 4740 XML TargetDomainName showed WIN11-01 (caller computer in this event), and event 4771 showed source address 192.168.50.21 and status 0x12 (restricted/revoked client credentials). This confirms the account locked in the retest and failure auditing recorded the authentication rejection. Earlier unsuccessful searches remain historical findings. Manual unlock and fresh sign-in after this retest are pending. Screenshots retained privately; identifiers excluded from public write-up.

## Final manual recovery – verified

At 13:12 UK time, ADUC Account tab explicitly showed the fictional employee was currently locked out. Following the manual unlock steps (select Unlock account, apply and confirm), at 13:15 the Windows desktop displayed the employee's name. Recovery within roughly three minutes of the locked-state screenshot is consistent with manual unlock before the 15-minute automatic timeout. Existing-password sign-in was the instructed procedure; no new reset was required or reported. Guided task. Before/after evidence retained privately. Lockout and sign-in recovery exercise complete.