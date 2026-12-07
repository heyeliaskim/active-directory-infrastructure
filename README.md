# 02 - Active Directory Infrastructure Lab
**Domain Setup, Identity Management, Access Control**

## Overview

This project establishes an Active Directory environment for Woof Technologies, a fictional organization, to simulate centralized identity management, resource administration, and access control.

The domain was structured around departmental and administrative requirements, using organizational units and security groups to simplify account management and permission assignments. PowerShell was used to automate employee account provisioning, reducing repetitive administrative tasks.

Delegated helpdesk permissions were configured and tested to verify that support personnel could perform assigned administrative tasks without unnecessary privileges.

## Lab Architecture

<img width="821" height="585" alt="infra-lab-architecture" src="https://github.com/user-attachments/assets/e3a58193-52d5-46da-9f1a-f3f07609fcf0" />


- Domain: corp.woof.test
- DC01 (Windows Server 2022): AD DS and DNS – 192.168.23.100
- WIN11-01 (Windows 11 Pro): Domain-joined workstation
- Hypervisor: VMware Workstation Pro

---

## Part 1 — AD DS

A Windows Server 2022 VM (DC01) uses a static IP address so that devices can consistently reach the domain controller and DNS server. After installing the AD DS and DNS Server roles, DC01 was promoted to a domain controller, establishing a new Active Directory forest with the root domain corp.woof.test.

Active Directory uses DNS to find domain controllers and communicate with domain services. If DNS is not configured correctly, computers may have trouble joining the domain, authenticating users, and applying Group Policy settings.

<img width="897" height="837" alt="infra-dns" src="https://github.com/user-attachments/assets/5988a130-7b69-4e5c-a270-b8c1999b7156" />


---

## Part 2 — Organizational Units and Security Groups

Directory objects are organized into departmental OUs, with separate OUs for users and computers within each department. This allows Group Policies and delegated administrative permissions to be applied to specific users and computers.

<img width="772" height="636" alt="infra-ou" src="https://github.com/user-attachments/assets/df997bff-487e-4d8f-8eb1-d8c3098d56c2" />


Security groups were created based on departments and job responsibilities to support role-based access control (RBAC). Assigning permissions to groups rather than individual users simplifies access management as employees join, leave, or change roles within an organization.

<img width="865" height="546" alt="infra-sec-group" src="https://github.com/user-attachments/assets/2ceddf41-a470-434c-9936-674cc0f08132" />


---

## Part 3 — Automated User Provisioning

To simulate employee onboarding, a CSV file was created containing fictional employee information, including names, usernames, and departments. PowerShell was used to import the employee data and automate user account creation.

Automating account creation saves time and ensures that user accounts are configured and assigned to the appropriate groups consistently.

**PowerShell Automation**

ChatGPT assisted with the development of PowerShell scripts, which I reviewed, modified, and tested to automate the following administrative tasks:
- User account creation
- OU and security group creation
- Security group membership assignments
- Bulk password resets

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

Several errors occurred during automated user provisioning. To isolate the issues, I separated the process into four steps: account creation, password configuration, group assignments, and account activation. This made it easier to troubleshoot errors and verify each step before moving on to the next.

---

## Part 4 — Domain Integration

**Network Connectivity**

Before joining the Windows 11 workstation to the domain, connectivity between the workstation and DC01 needed to be verified. Ping requests failed because the VMs were configured to different networks in the hypervisor settings. I corrected the settings and confirmed that both machines could communicate with each other.

**DNS**

The workstation was configured to use DC01 as its DNS server. During testing, nslookup returned 192.168.23.3 for corp.woof.test instead of the expected domain controller IP address (192.168.23.100). Correcting the DNS records in the forward lookup zone on DC01 allowed the domain to resolve to the correct IP address.

The ipconfig /all, ping, and nslookup commands helped verify network settings, connectivity, and DNS resolution. The nltest command confirmed that the workstation could locate the domain controller before joining the domain.

<img width="1341" height="543" alt="infra-network-connect" src="https://github.com/user-attachments/assets/15d4f658-aee7-4584-adb9-fbc0d9190c6c" />



**Domain User Authentication**

After verifying network connectivity and DNS resolution, the workstation was renamed to WIN11-01 and joined to the domain.

Initial login attempts with a domain user account failed because of an incorrect temporary password configured during account creation. After resetting the password using PowerShell, I successfully logged in and changed the temporary password when prompted, confirming that domain user authentication was working.

---

## Part 5 — Remote Administration

Remote Server Administration Tools (RSAT) on WIN11-01 allow for remote management of Active Directory. This allows administrators and helpdesk technicians to perform routine administrative tasks without having to log directly into the domain controller.

**Dedicated Helpdesk Account**

A dedicated helpdesk account (helpdesk01) was created and added to the IT_Helpdesk security group. Using the Delegation of Control Wizard in ADUC, the group received password reset permissions without giving its members full administrative access.

<img width="775" height="638" alt="infra-delegated" src="https://github.com/user-attachments/assets/f50a806a-ef1b-441a-9789-b9528cfa3859" />



### Permission Validation

To test the delegated permissions, I logged into WIN11-01 using the helpdesk01 account and opened Active Directory Users and Computers. The password reset for an HR employee was successful, but the attempt to create a new user account was denied.

<img width="855" height="483" alt="infra-permission-validation" src="https://github.com/user-attachments/assets/9d2bc787-fa83-4daf-b0af-f53b0968061b" />

<img width="1336" height="559" alt="infra-permission-validation2" src="https://github.com/user-attachments/assets/cc777cd5-fdbb-4775-8e80-990a003e2002" />

These results confirmed that the helpdesk account could perform the tested password reset task without having unnecessary account creation permissions.

## Wrap Up
A takeaway from this project was the importance of DNS in an Active Directory environment. Even when devices can communicate with each other, incorrect DNS configurations can prevent domain services from working properly.

This project also reinforced the importance of least privilege. Configuring permissions is only part of the process. Testing both allowed and restricted actions helps verify that users have the access they need without unnecessary privileges.

The next project builds on this environment by using Group Policy to configure security auditing and Wazuh to detect and investigate Active Directory activity.
