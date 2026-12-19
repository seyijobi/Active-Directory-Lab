# Week 7 – Finance drive policy

19 December 2026

## Existing configuration inspection

In Group Policy Management, inspected GPO-Finance-Drive-Mapping. GPO enabled, linked to Employees OU with enabled link, Enforced No, Security Filtering Authenticated Users, no WMI filter. User Configuration > Preferences > Windows Settings > Drive Maps contains F: with Replace action, path `\\SRV-DC01\Finance`. The item-level targeting editor shows User in group LAB\SG-Finance. This means the individual drive preference is targeted by group membership within the policy's applicable user scope. Share and NTFS permissions determine actual resource access. Existing configuration inspected; no changes made in this exercise. Client drive mapping and permissions remain to be tested. Guided; screenshot evidence retained privately with directory identifiers excluded from public write-up.

## Finance member access test

SG-Finance membership was reopened after correcting an offboarding discrepancy and showed only the active Finance test user. Client File Explorer displayed Finance (F:) and HR (G:). The trainee reported opening Finance, creating a test text file, editing/saving it and renaming it successfully. Mapping visible in screenshot; individual file operations reported by trainee. GPO processing, HR mapping source and actual HR access remain to be evaluated. Guided exercise.