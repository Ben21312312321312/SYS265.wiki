**Tech Journal: Active Directory Management via PowerShell**

### **Creating an Organizational Unit (OU) via PowerShell**
To create an OU named **Software Deploy** within a domain using PowerShell, run the following command:
```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=rubeus,DC=local"
```
**Explanation:**
- `New-ADOrganizationalUnit` is the cmdlet to create an OU.
- `-Name "Software Deploy"` specifies the name of the new OU.
- `-Path "DC=rubeus,DC=local"` defines where in Active Directory the OU should be created.

#### **Common Issues & Fixes:**
- **Issue:** "The term 'New-ADOrganizationalUnit' is not recognized."
  - **Fix:** Ensure the **Active Directory module** is installed by running:
    ```powershell
    Import-Module ActiveDirectory
    ```
  - If missing, install it with:
    ```powershell
    Install-WindowsFeature -Name RSAT-AD-PowerShell -IncludeManagementTools
    ```
- **Issue:** "Access is denied."
  - **Fix:** Ensure you are running PowerShell **as an Administrator**.

---

### **Deleting an OU via PowerShell**
To remove an OU, first disable **deletion protection** (if enabled), then delete it:
```powershell
Get-ADOrganizationalUnit -Filter "Name -eq 'Software Deploy'" | Set-ADObject -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Software Deploy,DC=rubeus,DC=local" -Confirm:$false
```

**Common Issues & Fixes:**
- **Issue:** "You do not have permission to delete this OU."
  - **Fix:** Ensure your user account has **Domain Admin** privileges.
- **Issue:** "Object is protected from accidental deletion."
  - **Fix:** Use the `Set-ADObject -ProtectedFromAccidentalDeletion $false` command before deletion.

---

### **Moving Items to a New OU (PowerShell & GUI)**
To move a **computer (WKS01)** and a **user account** to a new OU:
```powershell
Move-ADObject -Identity "CN=WKS01,OU=Test OU,DC=rubeus,DC=local" -TargetPath "OU=Software Deploy,DC=rubeus,DC=local"
Move-ADObject -Identity "CN=YourUserAccount,OU=Test OU,DC=rubeus,DC=local" -TargetPath "OU=Software Deploy,DC=rubeus,DC=local"
```

**GUI Alternative:**
1. Open **Active Directory Users and Computers (ADUC)** (`dsa.msc`).
2. Locate the object (computer/user), right-click it, and select **Move**.
3. Choose the **Software Deploy OU** and confirm.

---

### **Searching the Event Log Using PowerShell**
To find logs related to **Group Policy Software Installation**, use:
```powershell
Get-WinEvent -LogName System | Where-Object { $_.ProviderName -eq "Application Management Group Policy" -and $_.Message -match "PuTTY" }
```

Or to display **only the latest log**:
```powershell
Get-WinEvent -LogName System -MaxEvents 10 | Where-Object { $_.ProviderName -eq "Application Management Group Policy" -and $_.Message -match "PuTTY" } | Format-List TimeCreated, Message
```

**GUI Alternative:**
1. Open **Event Viewer** (`eventvwr.msc`).
2. Navigate to **Windows Logs > System**.
3. Click **Filter Current Log** and select **Application Management Group Policy**.
4. Look for logs confirming successful software installation.

---

### **Conclusion**
By using PowerShell, managing OUs, moving objects, and tracking Group Policy deployments becomes more efficient. Automating these tasks with scripts can greatly streamline Active Directory administration.

**Additional Reading:**
- [[Microsoft Docs: Active Directory PowerShell](https://docs.microsoft.com/en-us/powershell/module/activedirectory/)](https://docs.microsoft.com/en-us/powershell/module/activedirectory/)
- [[Event Viewer Logs Guide](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/eventvwr)](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/eventvwr)