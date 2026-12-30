# Azure Active Directory & Windows Server Home Lab

## Project Overview
Deployed a cloud-based Windows Server virtual machine in **Microsoft Azure** (accessed securely via **Azure Bastion**) to simulate an enterprise corporate domain (`lab.local`). Configured and administered the environment exclusively using **PowerShell** to build foundational Help Desk and System Administration skills.

## Technologies & Protocols Used
* **Cloud Infrastructure:** Microsoft Azure (Virtual Machines, Azure Bastion)
* **Operating System:** Windows Server
* **Core Services:** Active Directory Domain Services (AD DS), DNS
* **Administration:** Windows PowerShell

---

## Lab Walkthrough & Implementation

### Phase 1: Installing AD DS & Domain Controller Promotion
Installed the Active Directory Domain Services role and management tools, then promoted the server to a Domain Controller for `lab.local`.

```powershell
# Install AD DS role and management tools
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Promote server to a Domain Controller and configure DNS
Install-ADDSForest -DomainName "lab.local" -InstallDns
```

![AD DS Installation](01-adds-install-and-dsrm-error.png)
![Domain Controller Promotion](02-domain-controller-promoted.png)

### Phase 2: User & Security Group Provisioning
Simulated employee onboarding by provisioning a domain account for **Jack Smith (`jsmith`)**, assigning him to the **Sales-Department** global security group, and auditing group membership.

```powershell
# Create new domain user
New-ADUser -Name "Jack Smith" -GivenName "Jack" -Surname "Smith" -SamAccountName "jsmith" -UserPrincipalName "jsmith@lab.local" -AccountPassword (ConvertTo-SecureString "Welcome2027!" -AsPlainText -Force) -Enabled \$true

# Create security group and assign user
New-ADGroup -Name "Sales-Department" -GroupScope Global
Add-ADGroupMember -Identity "Sales-Department" -Members "jsmith"

# Verify group membership
Get-ADGroupMember -Identity "Sales-Department"
```

![User and Group Provisioning](03-user-and-group-provisioning.png)

### Phase 3: Help Desk Password Reset Simulation
Simulated a standard Tier 1 Help Desk ticket to reset a locked/forgotten user password via PowerShell.

```powershell
# Force administrative password reset
Set-ADAccountPassword -Identity "jsmith" -Reset -NewPassword (ConvertTo-SecureString "NewPass2027!" -AsPlainText -Force)
```

![Password Reset Troubleshooting](04-password-reset-troubleshooting.png)

---

## Troubleshooting & Lessons Learned
* **DSRM Password Complexity Policy:** Initial Domain Controller promotion failed (`Test.VerifyDcPromoCore.DCPromo.General.42`) because the Directory Services Restore Mode password did not meet default complexity rules. Resolved by supplying a compliant passphrase combining uppercase, lowercase, numbers, and symbols.
* **Duplicate Object & Identity Validation:** Encountered `ADException` when attempting to recreate an existing group (`Sales-Department`) and `ADIdentityNotFoundException` when targeting a non-existent username (`jdoe`). Verified active directory identities and targeted the exact `SamAccountName` (`jsmith`) to complete the ticket.
