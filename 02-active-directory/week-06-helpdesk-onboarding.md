# Week 6 – Helpdesk group onboarding

Date: 18 December 2026

## Issue and impact

A fictional new helpdesk employee needed membership of the departmental security group. The account existed in the IT Support OU but had no membership in SG-Helpdesk. Group-based access would therefore be unavailable wherever that group had been granted permissions.

## Investigation and cause

In Active Directory Users and Computers, the trainee confirmed the user and group existed. Selecting the group and choosing **Add to a group** opened a group picker. Entering a user account returned **Name Not Found** because the picker accepted groups or built-in security principals. The same error recurred when the user name was entered into the group picker again.

## Fix

1. Select the employee user object in Active Directory Users and Computers.
2. Right-click and choose **Add to a group**.
3. Enter SG-Helpdesk as the destination group and confirm the selection.
4. Open the user's Properties > Member Of.

## Verification

The final screenshot showed both Domain Users (primary group) and SG-Helpdesk (under Employees/IT Support). Directory membership was verified. Resource access and a fresh client logon were not tested.

## Learning and prevention

Check the selected object and the object type in the picker before entering a name. An OU organises directory objects. Group membership must be assigned separately. In a workplace, confirm authorised access requirements before making changes.

Assistance: guided exercise, with troubleshooting hints and corrective steps. Time taken: not measured. Before and after screenshots retained in the private training records.

## Employee transfer – group removal

Scenario: a fictional helpdesk employee transfers to Finance. The trainee removed the employee from SG-Helpdesk using the group Properties > Members interface and applied the change. Reopened the employee's Properties > Member Of and verified only Domain Users remained, including the primary group. The group itself was preserved. Existing sessions and actual resource access were not tested. Subsequent screenshot confirmed the employee's user object in the Finance OU alongside SG-Finance. Follow-up independent practice confirmed the employee's Member Of tab listed Domain Users and SG-Finance, with no SG-Helpdesk membership. The trainee completed the repeated group assignment without further procedural prompts. Directory membership verified by screenshot; effective resource access remains untested.

Workplace relevance: remove obsolete role-based permissions during a transfer to maintain least privilege. Verify membership after saving, and test effective access separately when assigned resources exist. Assistance: guided; time not measured. Before and after screenshots retained privately.

## Domain-wide account search

Used ADUC Find at the domain root. An unfiltered Users, Contacts, and Groups search returned 59 items. Advanced criteria User > Logon Name > Present returned four results, all displayed as User. This filter finds accounts with a populated logon name. It does not establish the total number of user objects, enabled accounts or memberships. This is useful when locating employees across OUs. Guided exercise verified by screenshots.