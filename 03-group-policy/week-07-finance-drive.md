# Week 7 – Finance drive policy

19 December 2026

## Existing configuration inspection

In Group Policy Management, inspected GPO-Finance-Drive-Mapping. GPO enabled, linked to Employees OU with enabled link, Enforced No, Security Filtering Authenticated Users, no WMI filter. User Configuration > Preferences > Windows Settings > Drive Maps contains F: with Replace action, path `\\SRV-DC01\Finance`. The item-level targeting editor shows User in group LAB\SG-Finance. This means the individual drive preference is targeted by group membership within the policy's applicable user scope. Share and NTFS permissions determine actual resource access. Existing configuration inspected; no changes made in this exercise. Client drive mapping and permissions remain to be tested. Guided; screenshot evidence retained privately with directory identifiers excluded from public write-up.
