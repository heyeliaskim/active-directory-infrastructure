# 02 — Active Directory Infrastructure Lab
Identity Management, Administrative Automation, Access Control

## Overview

Woof Technologies requires a centralized approach to managing employee identities, domain resources, and administrative permissions.

This project establishes an Active Directory environment to support centralized authentication, identity management, and access control within the organization.

The domain was structured around departmental and administrative requirements, using organizational units and security groups to simplify account management and permission assignments. PowerShell was used to automate employee account provisioning, reducing repetitive administrative work and standardizing account configurations.

Delegated helpdesk permissions were configured and tested to allow routine account administration without granting unnecessary privileges.

## Lab Architecture

<img width="821" height="585" alt="infra-lab-architecture" src="https://github.com/user-attachments/assets/e3a58193-52d5-46da-9f1a-f3f07609fcf0" />


- Domain: corp.woof.test
- DC01 (Windows Server 2022): AD DS and DNS – 192.168.23.100
- WIN11-01 (Windows 11 Pro): Domain-joined workstation
- Hypervisor: VMware Workstation Pro

---

## Part 1 — AD DS

To establish centralized authentication and domain administration, DC01 was configured with a static IP address to provide a consistent network address for domain and DNS services.

After installing the AD DS and DNS Server roles, I promoted DC01 to a domain controller and established a new Active Directory forest with the root domain corp.woof.test.

Active Directory relies on DNS to locate domain controllers and other domain services. Incorrect DNS configurations can prevent domain joins, user authentication, and Group Policy application even when basic network connectivity is available.

<img width="897" height="837" alt="infra-dns" src="https://github.com/user-attachments/assets/5988a130-7b69-4e5c-a270-b8c1999b7156" />


---

## Part 2 — Organizational Units and Security Groups

Directory objects were organized into departmental OUs, with separate OUs for users and computers. This structure allows Group Policy settings and delegated administrative permissions to be applied based on organizational requirements.

<img width="772" height="636" alt="infra-ou" src="https://github.com/user-attachments/assets/df997bff-487e-4d8f-8eb1-d8c3098d56c2" />

Security groups were created based on departmental and job responsibilities to support role-based access control (RBAC). Assigning permissions to security groups rather than individual accounts simplifies access management as employees join, leave, or change roles within the organization.

<img width="865" height="546" alt="infra-sec-group" src="https://github.com/user-attachments/assets/2ceddf41-a470-434c-9936-674cc0f08132" />


---

## Part 3 — Automated User Provisioning

To standardize employee account provisioning, I used PowerShell to import employee information from a CSV file and automate account creation and security group assignments.

Automating these tasks reduces repetitive administrative work and helps maintain consistent account configurations across departments.

**PowerShell Automation**

I developed PowerShell scripts with assistance from ChatGPT, reviewing, modifying, and testing the scripts to automate the following administrative tasks:
- User account creation.
- OU and security group creation.
- Security group membership assignments.
- Bulk password resets.

<img width="573" height="806" alt="infra-ise" src="https://github.com/user-attachments/assets/df8be57d-c3ed-4986-a69e-dd386efff75a" />



Key PowerShell Cmdlets
- Import-Csv — Import employee data from a CSV file.
- New-ADOrganizationalUnit — Create OUs.
- New-ADUser — Create domain user accounts.
- New-ADGroup — Create security groups.
- Add-ADGroupMember — Add users to security groups.
- Set-ADAccountPassword — Reset user account passwords.
- Get-ADUser — Retrieve user account information.


**Troubleshooting**

Errors during automated account provisioning made it difficult to identify which part of the process was failing.

I separated provisioning into four stages: account creation, password configuration, security group assignments, and account activation. This allowed each stage to be tested independently, helping isolate configuration errors before accounts were activated.

In production, automated provisioning should also include input validation, error handling, activity logging, and safeguards against incorrect permission assignments.

---

## Part 4 — Domain Integration

**Network Connectivity**

Before joining WIN11-01 to the domain, I verified network connectivity with DC01.

Initial ping requests failed because the virtual machines were connected to different virtual networks. After correcting the VMware network settings, I confirmed connectivity between both systems.

**DNS**

WIN11-01 was configured to use DC01 as its DNS server to support domain controller discovery and access to Active Directory services.

During testing, nslookup returned 192.168.23.3 for corp.woof.test instead of the expected domain controller address, 192.168.23.100. I corrected the DNS records in the forward lookup zone and verified that the domain resolved to the correct IP address.

- **ipconfig /all** — Verify IP addressing and DNS client configuration.
- **ping** — Test basic network reachability.
- **nslookup** — Verify DNS resolution.
- **nltest** — Confirm domain controller discovery.


<img width="1341" height="543" alt="infra-network-connect" src="https://github.com/user-attachments/assets/15d4f658-aee7-4584-adb9-fbc0d9190c6c" />



**Domain User Authentication**

After verifying network connectivity and DNS resolution, the workstation was renamed to WIN11-01 and joined to the domain.

Initial domain user authentication failed because of an incorrect temporary password. I reset the password using PowerShell and verified that the user could authenticate and change the temporary password at the next logon.

Testing confirmed that the workstation could connect to the domain and support centralized user authentication.

---

## Part 5 — Remote Administration

RSAT was installed on WIN11-01 to support remote Active Directory administration. This allows authorized administrators and helpdesk technicians to perform routine account management tasks without logging directly into the domain controller.

**Dedicated Helpdesk Account**

To separate routine helpdesk responsibilities from privileged domain administration, a dedicated helpdesk account (helpdesk01) was created and added to the IT_Helpdesk security group. Password reset permissions were delegated to the group using the Delegation of Control Wizard in ADUC.


<img width="775" height="638" alt="infra-delegated" src="https://github.com/user-attachments/assets/f50a806a-ef1b-441a-9789-b9528cfa3859" />

Delegating specific administrative tasks allows helpdesk technicians to resolve common account issues without requiring domain administrator privileges.

### Permission Validation

To verify that the delegated permissions enforced the intended administrative boundaries, I logged into WIN11-01 using the helpdesk account and tested two administrative tasks:
- Resetting an HR employee's password — Successful.
- Creating a new domain user account — Access denied.

  
<img width="855" height="483" alt="infra-permission-validation" src="https://github.com/user-attachments/assets/9d2bc787-fa83-4daf-b0af-f53b0968061b" />

<img width="1336" height="559" alt="infra-permission-validation2" src="https://github.com/user-attachments/assets/cc777cd5-fdbb-4775-8e80-990a003e2002" />

The results confirmed that the helpdesk account could perform the authorized password reset task while remaining restricted from creating domain user accounts.

This allows routine account issues to be resolved by helpdesk technicians without granting unnecessary administrative privileges.

## Project Outcomes and Production Considerations

The Active Directory environment establishes centralized identity management, authentication, and administrative access controls for Woof Technologies.

Departmental OUs, security groups, and automated account provisioning provide a foundation for consistent identity management as organizational requirements change.

Testing demonstrated that network connectivity alone does not guarantee access to domain services. DNS resolution, domain controller discovery, and authentication must also be verified.

Permission testing confirmed that delegated helpdesk access supported routine password resets while restricting unauthorized account creation.

In production, additional considerations would include domain controller redundancy, backup and recovery, secure administrative access, periodic permission reviews, and employee account lifecycle management.

The next project extends this infrastructure by implementing centralized security auditing and monitoring to identify suspicious authentication activity and unauthorized account changes.
