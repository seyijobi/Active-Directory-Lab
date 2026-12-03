# Active Directory Lab

Windows domain administration practice using a Windows Server lab and a Windows 11 client.

## Completed exercise
Created or managed a lab user and checked membership of the LabHelpdesk security group. On the domain-joined client, `whoami` returned the lab domain identity and `whoami /groups` showed LabHelpdesk as an enabled group.

## GUI procedure
1. On the domain controller, open Server Manager > Tools > Active Directory Users and Computers.
2. Locate the lab user and open Properties > Member Of.
3. Inspect the security group membership.
4. Sign in on the client and verify the identity and group membership.

## Concepts
A user represents an account, a computer represents a domain device, and a security group is used to assign permissions collectively.

## Further practice
Group Policy deployment, delegated password resets and access troubleshooting. These are learning objectives, not claimed completed results.
