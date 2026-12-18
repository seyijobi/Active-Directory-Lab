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
