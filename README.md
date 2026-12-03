# IT Home Lab Portfolio

I use a Windows virtual machine to practice troubleshooting
and document how I work through common IT support tasks.

## Lab 001 | Windows Network Diagnostics

**Goal:** Check the network configuration of my Windows VM.

**What I did:** Ran `ipconfig /all` and reviewed the active
network adapter, IP address, default gateway, and DNS settings.

**What I verified:** Successfully executed ipconfig /all and verified that all intended local network settings were correct.
DNS functionality and communication between virtual machines will be verified in future labs.

**What I learned:** [I learned how to use ipconfig /all to review a Windows computer’s IP address, default gateway, and DNS settings. If a user says they can’t get online, I can use that information to decide what to check next. For example, if the IP address starts with 169.254, I’d check whether the computer received an address from DHCP. If connections by IP address work but websites don’t load by name, I’d check DNS.]

---

## Lab 002 | Active Directory & DNS Deployment

**Status:** Completed — December 2, 2026

**Goal:** Deploy and configure Active Directory Domain Services and DNS within a simulated corporate network.

### Environment
- Windows Server 2025
- Oracle VirtualBox
- Server Name: DC01
- Domain: corp.example.test
- Static IP: 192.168.50.10
- Internal Network: CORP-LAB

### What I Did
- Installed Active Directory Domain Services (AD DS).
- Created a new Active Directory forest and domain.
- Promoted DC01 to a domain controller.
- Configured DNS and Global Catalog.
- Authenticated as a domain administrator.
- Verified DNS A and SRV records.
- Tested domain controller discovery.

### Commands Used

| Command | Purpose |
|---|---|
| `whoami` | Verify authenticated user |
| `nslookup` | Test DNS resolution |
| `Get-Service DNS` | Verify DNS service status |
| `Resolve-DnsName` | Verify DNS records |
| `nltest /dsgetdc:corp.example.test` | Locate domain controller |

### Troubleshooting
During DNS verification, I encountered DNS timeout messages. I checked the DNS service status and performed direct DNS queries using PowerShell.

I also identified and corrected a domain name typo during SRV record verification.

Subsequent DNS record and domain controller discovery tests were successful. The cause of the initial timeouts was not confirmed.

### What I Verified
- DNS service was running.
- Domain A record resolved to 192.168.50.10.
- LDAP SRV record pointed to DC01.
- Domain controller discovery completed successfully.

### What I Learned
I learned how Active Directory provides centralized authentication and how DNS helps computers locate domain controllers and network services.

I also gained practical experience using PowerShell to troubleshoot DNS queries, verify services, and validate a Windows Server deployment.

### Skills Demonstrated
- Active Directory administration
- Windows Server configuration
- DNS troubleshooting
- PowerShell diagnostics
- Network configuration
- Technical documentation

---

## Lab 003 | Active Directory – Identity & Access Management

**Status:** Completed — December 2, 2026

**Goal:** Implement centralized identity management and departmental security group assignments within a simulated corporate Active Directory environment.

### Environment

- Windows Server 2025
- Oracle VirtualBox
- Domain Controller: DC01
- Domain: corp.example.test
- Active Directory Users and Computers
- Windows PowerShell

### What I Did

- Created departmental Organizational Units (OUs).
- Provisioned three employee domain accounts.
- Configured initial password settings.
- Created departmental security groups.
- Assigned users to groups based on departmental responsibilities.
- Conducted a group membership access review.
- Verified group memberships using PowerShell.

### Identity Management Structure

| Department | Username | Security Group |
|---|---|---|
| IT | jwilliams | SG-IT |
| Human Resources | tmorgan | SG-HR |
| Finance | acarter | SG-Finance |

### PowerShell Commands

- `Get-ADGroupMember -Identity "SG-IT"`
- `Get-ADGroupMember -Identity "SG-HR"`
- `Get-ADGroupMember -Identity "SG-Finance"`

### Security Concepts

- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Account Provisioning
- Access Reviews
- Privilege Creep Prevention

### What I Verified

Successfully confirmed that all three departmental security groups contained their intended employee accounts using Active Directory Users and Computers and PowerShell.

Resource-level access enforcement will be tested in a subsequent lab.

### What I Learned

I learned how to centrally manage employee identities, organize directory objects, and assign security group memberships based on job responsibilities. I also gained practical experience reviewing group memberships and using PowerShell to verify identity management configurations.

### Evidence of Completion

[View Lab 003 Screenshots](screenshots/lab-003/README.md)
