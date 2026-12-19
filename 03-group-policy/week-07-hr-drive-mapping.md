# Week 7 – Automatic HR network drive

19 December 2026

## Scenario
Assign the HR department its network drive automatically using Group Policy Preferences.

## Configuration
1. Created GPO-HR-Drive-Mapping linked to Employees OU as instructed.
2. In User Configuration > Preferences > Windows Settings > Drive Maps, configured G: to `\\SRV-DC01\HR` with Update and reconnect as instructed.
3. On Common tab, set item-level targeting to Security Group. Initially entered the unqualified name; resolved the group via Check Names and verified LAB\SG-HR and its SID. Saved policy as instructed.
4. Refreshed policy on WIN11-01 and signed in as the HR test user. The trainee clarified no manual G: mapping had been created before the test.

## Verification
Explorer screenshot displayed HR (G:) as the sole mapped drive. `gpresult /r /scope:user` confirmed domain HR user on WIN11-01, the Human Resources OU, Group Policy applied by SRV-DC01 and both GPO-Finance-Drive-Mapping and GPO-HR-Drive-Mapping in applied GPOs. SG-HR was present; SG-Finance was absent. Both GPOs can apply to the user while individual mapped drive preferences are subject to their own group targeting. The HR drive appearance and Finance absence match intended targeting. Prior UNC tests confirmed HR access and Finance denial. Negative mapping test with Finance user remains pending.

Guided exercise. Time not measured. Screenshots retained privately. In production, test policies in a limited group before broader deployment.