# Overview
The objectives of this milestone are to set up a windows 10 VM that will be syspreped. The Windows 10 system will then have ADDS installed and promoted to a domain controller. The second objective of the milestone is to setup our vCenter environment. 

## Deliverables
1. SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4.  With session showing the logged in user, their primary ad groups, and the A records for the primary zone
<img width="655" height="371" alt="image" src="https://github.com/user-attachments/assets/d8f5cfc8-9ff9-47b5-bc8e-f0061f262378" />

2. Current vCenter summary including version
<img width="811" height="642" alt="image" src="https://github.com/user-attachments/assets/dee8572f-bd1b-433d-bd90-bb35b4e406ab" />
<img width="839" height="567" alt="image" src="https://github.com/user-attachments/assets/8bbc6cc7-9990-4058-bcc1-c6c5d2a087fa" />

3. Provide a screenshot showing your named domain administrator login
<img width="508" height="242" alt="image" src="https://github.com/user-attachments/assets/68d2f413-b353-4177-a75e-ee064f6acc44" />
<img width="614" height="421" alt="image" src="https://github.com/user-attachments/assets/150dabd1-3261-4ff5-844a-4273ac95f5a9" />
<img width="796" height="433" alt="image" src="https://github.com/user-attachments/assets/b3f60a2b-f7f5-40f5-a412-8038f2d7a82e" />


## Lab Procedure

### Creating the VM

- To start of this milestone, we went to our ESXi Host Client and added to ISOs to our datastore2. The ISOs that were added to the datastore were WinServer 19 (server eval) and VCSA. These were installed by going to Storage selecting the desired datastore, in this case datastore2. In data store2 chose ISOs then proceed to select Upload. This will open File Explorer where the desired ISOs can be selected and uploaded. These ISOs were found using this file path: X:\ISOs\F25\SYS350. 
- After the ISOs were installed the next step was to set up an ADDS Server. To set this up we needed to create a new windows VM to install the WinServer 19 on. The process for creating this will be shown through the following screenshots:

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/562e2299-2932-45b2-867a-878679795ce0" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/51ab5908-9b56-4046-b8e9-610b3d035d1c" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/6b68c404-c069-4908-a34f-e8ec7c8bf1b0" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/eeed4fab-8690-4d3a-bc35-6e7617a2c135" />

- The images above walk through the steps of creating the VM in the ESXi client host. There is one error in the screenshot directly above this one. The VM should start with being set up on the VM Network and not on the 350-Internal. After going through with the VM creation procedure, the next step is to do some basic setup on the system that way it is ready to be syspreped. 

### Sysprep Configurations

- After the VM is created launch a console for the VM as the Sysprep steps will happen on the VM itself. When the VM first launches it will ask for an Admin password to be set. DO NOT and I repeat DO NOT set an Admin password. As this system is being prepared for deployment through sysprep we do not want all of the deployed systems to already have an admin password. To skip this admin password process press ctrl+shift+f3. This is being skipped to have a clean Base snapshot, while still being able to configure some settings and syspreping the system. Doing this will bring up a OOBEsysprep pop-up, this can be ignored for now. 
- Now open PowerShell and run the sconfig command. There are multiple tasks that need to be completed through sconfig. The first of which is to go to updates and downlaod and install updates until there are no more to install. This will require searching for all updates, applying all updates, and continuously restarting the machine until the message no available updates comes up when trying to update again. Once there are no more updates, in sconfig set updates to manual. The last thing to do in sconfig is to set the time to Eastern Standard Time. 
- Once those steps have been completed go back to the ESXi web interface and install VMWare Tools. This is done by going to Action -> GuestOS -> Install VMWare Tools. This will mount the CD/ROM for the windows server. Now go back into the console. In power shell run setup64. Use the default options and restart the vm. 
- For the final steps in this process SSH needs to be installed, a deployer account needs to be created, and finally doing the actual Sysprep of the system. These steps can be completed with a few easy scripts. The first small script is used to download and start SSH. The first script is as follows:
    ```powershell
    Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
    Start-Service sshd
    Set-Service -Name sshd -StartupType 'Automatic'
    Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
    New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowershell\v1.0\powershell.exe" -PropertyType String -Force
    ```
   The next script that can be used is a script to create a deployer user. To do this the following script can be used:
   ```powershell
   Write-Host "Create a deployer user: Enter Password"
   $pw = Read-Host -AsSecureString
   New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
   Add-LocalGroupMember -Group Administrators -Member deployer
   ```
   The next script can be used to pull down unattend.xml and then start and complete the sysprep of the system:
   ```powershell
   wget https://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -Outfile C:\Unattend.xml
   C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
   #Command below sets power to high performance
   powercfg -setactive 8c5efda-e8bf-4a96-9a85-a6e23a8c635c
   ```

## Notes

### Changing Windows Time Server
The following commands are PowerShell commands that I used to change my windows system to be using "pool.ntp.org".
   ```powershell
   # Configure NTP server
   w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:yes /update

   # Restart Windows Time service
   net stop w32time
   net start w32time

   # Force immediate sync
   w32tm /resync

   # Verify configuration
   w32tm /query /status
   w32tm /query /peers
   ```

# Screenshots

<img width="671" height="674" alt="image" src="https://github.com/user-attachments/assets/f026ae7e-2fd3-4b5e-8940-59270bec7456" />

<img width="937" height="586" alt="image" src="https://github.com/user-attachments/assets/1431d347-fd01-4142-8be0-6e5533ec98ad" />

<img width="950" height="579" alt="image" src="https://github.com/user-attachments/assets/664d7216-1d5a-4aa0-aa75-34234216a027" />

<img width="941" height="580" alt="image" src="https://github.com/user-attachments/assets/467b36d4-1793-491c-a7f9-1e04a49a8589" />

<img width="943" height="580" alt="image" src="https://github.com/user-attachments/assets/990aca64-0e3a-4070-87b8-433f59ebb4cd" />

<img width="939" height="583" alt="image" src="https://github.com/user-attachments/assets/4dcebe30-1627-4b37-9c21-f650417063ad" />

<img width="943" height="573" alt="image" src="https://github.com/user-attachments/assets/ef82c8dc-dc2b-44a8-8f97-ba6f5320d1a3" />


