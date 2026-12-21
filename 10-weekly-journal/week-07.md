# Week 7 – Group Policy, network drives and permissions

19–21 December 2026

## My reflection

I configured Group Policy for departmental drive mapping and checked whether the policies were applied. When an HR user's mapped drive disappeared, I used `gpresult /r /scope:user` to check the user's applied policies and security group membership. I confirmed the shared folder remained accessible directly, then temporarily mapped the drive manually. I inspected the drive-mapping preference, found that its item-level targeting referenced the wrong security group, and corrected it. I disconnected the temporary mapping, ran `gpupdate /force` and signed out and back in. The drive reappeared. I can use this approach to investigate Group Policy and access problems in a workplace.

## Practical evidence

| Skill | Evidence |
|---|---|
| GPO scope and Finance mapping | [Finance policy](../03-group-policy/week-07-finance-drive.md) |
| Group-based NTFS and share access | [HR access case](../04-troubleshooting-case-studies/week-07-hr-direct-permission.md) |
| Automatic drive mapping | [HR policy](../03-group-policy/week-07-hr-drive-mapping.md) |
| Troubleshooting and ticket closure | [Missing drive case](../04-troubleshooting-case-studies/week-07-missing-hr-drive.md), [Ticket log](../05-ticket-log/week-07-ticket-log.md) |
| Read-only and Modify | [Company policies share](../03-group-policy/week-07-read-only-share.md) |

## Assessment

Knowledge quiz: 44/50 (88%), up from 36/50 in Week 6. Per-topic scores: Share/NTFS 9, Modify 10, OU/group membership 9, drive troubleshooting 8, inheritance 8. Practical gate met with guidance, with independent group and user creation, initial investigation and temporary workaround; corrective hint required for root cause resolution. Read-only and Modify test results documented with evidence limitations in the linked case. GPO application was verified; the Enforced link option is a separate configuration. Further practice: explain the distinction, verify exact effective permissions and avoid treating manual mapping alone as permanent resolution.

Next: Week 8 – GLPI service desk, tickets, priorities, SLAs and multi-client support. One simulated missing drive ticket resolved in the Week 7 ticket log.
