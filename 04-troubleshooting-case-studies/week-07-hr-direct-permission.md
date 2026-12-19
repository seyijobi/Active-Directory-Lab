# Week 7 – HR folder direct permission investigation

19 December 2026

## Scenario
A Finance test user could open the HR network drive. Investigated whether the access came from group membership or a direct permission.

## Evidence
- Client Explorer opened HR (G:), showing an empty folder.
- ADUC Member Of showed Domain Users and SG-Finance only.
- Server share path `C:\CompanyShares\HR`: explicit NTFS Allow Full control for individual Finance test user, applying to folder, subfolders and files. SYSTEM and administrative principals also had full control.
- Share permissions showed Everyone and Administrators Full Control.
- Effective Access for the Finance test user showed Full control including read, create, delete, permissions changes and ownership.

## Diagnosis
The direct NTFS grant explains the access despite absence of departmental group membership. Both share and NTFS permission layers must be reviewed. The direct grant may be an existing lab exception; no access changes were made during inspection. Next exercise will simulate an authorised revocation of the exception and verify access denial.

Guided troubleshooting. Time not measured. Screenshots retained privately.

## Fix and verification

Simulated HR approval to withdraw the user's temporary direct permission. Removed only the user's explicit NTFS entry, preserving SYSTEM and administrator permissions. Screenshot of the HR folder permissions showed the remaining three administrative entries. Reopened HR from the client: an explicit network access-denied message appeared. Finance test files were visible behind the dialog, supporting continued Finance access. Before/after screenshot evidence retained privately. Guided. Lesson: inspect effective access and direct grants when group membership alone does not explain access, then validate both denied and retained access.

## Group-based access preparation

Created SG-HR in the Human Resources OU following a goal-only prompt specifying Global and Security. Screenshot confirms security group and location; Global scope was requested but not independently shown. HR group permissions and test user remain pending.

Created fictional HR user in Human Resources OU and added to SG-HR following a goal-only prompt. Reopened Member Of screenshot showed Domain Users and SG-HR with Apply disabled. Account configuration and group membership demonstrated without further procedural assistance; temporary-password setting and login not independently verified. Group-based folder permission assignment pending.

## Group-based access test

Added SG-HR to NTFS ACL; initial entry was read-only. Corrected to Allow Modify, applying to folder, subfolders and files, and reopened advanced permissions to verify. Existing administrative permissions preserved. On client under the instructed HR test user, opened the HR UNC path, screenshot showed a new text file (1 KB). Subsequent Finance UNC path returned explicit permission denied while HR file remained visible. User acknowledged manual G: mapping instructions; actual mapped drive screenshot and edit/rename/delete results were not captured. Positive HR access and negative Finance access evidenced; automatic HR mapping pending.