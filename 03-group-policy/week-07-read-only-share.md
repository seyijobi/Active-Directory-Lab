# Week 7 – Company policy share permissions

21 December 2026

## Scenario
Employees need to read company policy documents; HR staff maintain them.

## Configuration
Created `C:\CompanyShares\Company Policies` with a fictional policy text file. Inspected inherited entries, disabled inheritance and converted entries to explicit permissions. Removed the two built-in Users entries and CREATOR OWNER; retained Administrators and SYSTEM Full control. Added Domain Users Read & execute and SG-HR Modify for folder, subfolders and files. An initial object lookup failed due to misspelling Domain; corrected and resolved the group. Screenshot confirmed four saved NTFS entries. Shared the folder as `\\SRV-DC01\CompanyPolicies`. Share permission screenshot confirms Domain Users Read and presence of SG-HR and Administrators. Trainee reported configuring SG-HR Change and Administrators Full Control; individual selections not captured.

## Verification
Finance test user opened/read the document and reported create and rename denied. Notepad permission error screenshot was captured, and subsequent inspection of document ACL confirmed Domain Users read data allowed, write and delete unchecked. Exact operation that triggered the Notepad error was not explicitly confirmed. HR test user reported create, read, edit, rename and delete of a new file all succeeded. User-reported tests distinguished from screenshots. Finance delete and save denial not separately reported. No ordinary users were granted explicit Deny.

## Learning
Combine Share and NTFS permissions for network access; within each layer applicable Allow entries accumulate, subject to applicable Deny entries. Use security groups to assign access by role. Verify on a standard user and a user with broader authorised access. Assistance: guided, including correcting object name and removing remaining CREATOR OWNER entry. Time not measured. Evidence retained privately.