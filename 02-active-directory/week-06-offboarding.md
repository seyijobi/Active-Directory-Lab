# Week 6 – Employee offboarding

19 December 2026

## Scenario and impact
A fictional employee left the company. The simulated HR request authorised revocation of access.

## Steps
1. In Active Directory Users and Computers on SRV-DC01, recorded the employee's membership of Domain Users and SG-Finance.
2. Disabled the account. The ADUC account icon displayed the disabled indicator.
3. Removed the departmental security group membership, retaining the primary Domain Users group and the user object.
4. Tested a fresh sign-in from the Windows 11 client.

## Verification
The Member Of screenshot showed only Domain Users, with Apply available before the instructed save. The subsequent client screenshot showed the explicit message that the account had been disabled. The new sign-in was denied. The screenshot did not identify the username, but was supplied in response to the instructed test for the fictional employee. Existing sessions, resource access and other services were not independently tested. Saved membership can be reconfirmed in ADUC.

## Workplace application
Follow the authorised departure process, document the prior permissions, revoke access, terminate active sessions where appropriate, preserve required records and verify the result. Retain or delete accounts according to policy. Assistance: guided. Duration not measured. Before/after screenshots retained privately.

## Follow-up verification

On 19 December, inspection of SG-Finance during Week 7 showed both the enabled Finance test user and the disabled offboarded employee still listed as members. Earlier Member Of screenshot had Apply enabled, so the group change was not confirmed as saved. Cause of the persistent membership is unverified. New sign-in denial remains verified. Remove the disabled user's group membership and reopen group properties to verify the change.

Corrective action: removed the disabled employee from SG-Finance, applied and reopened group properties. Final Members screenshot listed only the enabled Finance test user and Apply was disabled. Group removal verified. Account remains disabled. Guided correction.