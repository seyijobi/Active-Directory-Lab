# Missing HR network drive – simulated support incident

19 December 2026 | LAB-W07-01 | Medium priority (lab)

## Issue and impact
HR employee could not see G: in File Explorer. Access through the UNC path remained available.

## Investigation
The trainee asked about scope and the last working time, planned to inspect the affected computer and checked `gpresult /r /scope:user`. Output confirmed both drive GPOs were applied and the user belonged to SG-HR. Direct UNC access to the HR share succeeded. The fault had been deliberately introduced by changing the HR drive preference item-level target to SG-Finance while keeping the G: path and action unchanged. A GPO backup was requested before the simulation but its result was not captured.

## Fix
1. Temporarily mapped G: manually through File Explorer to restore access. Screenshot confirmed the drive and the trainee confirmed it opened.
2. Reviewed the HR drive preference in Group Policy Management and corrected the targeting to the HR group as reported.
3. Disconnected the temporary mapping, refreshed Group Policy with `gpupdate /force` and signed out and back in.
4. Trainee reported that the GPO-mapped HR drive returned. Final screenshot at 18:43 UK time shows the HR test user signed in on WIN11-01, HR (G:) mapped and Finance absent following the reported permanent correction. Earlier screenshot represented the temporary manual mapping. Incident resolved; final configuration change was reported by trainee.

## Prevention and learning
Verify both GPO scope and item-level targeting. Confirm share access via UNC before changing permissions. Test with a fresh sign-in and no temporary mapping, retain GPO backups, verify access and document the actual fix. Assistance: guided fault setup, independent investigation and temporary workaround, corrective hint for permanent fix. Incident exercise spanned approximately 17:55 to after 18:24; actual hands-on resolution time not measured. Before, temporary recovery and final restoration screenshots retained privately. Assessment 9/10.
