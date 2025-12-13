# Linked Clones and Automation

## Objective
The objective of this milestone is make a linked clone in Hyper-V, and learning the process for making linked clones. The other objective of this lab is to create a script for automating the creation of linked clones in Hyper-V. 


# Deliverables

 1. Hunt down the VHD file associated with your Ubuntu Base Image and give that file read only permissions.
<img width="572" height="575" alt="image" src="https://github.com/user-attachments/assets/6fee1e3a-5d49-42a7-8f38-d8577eec7520" />

The screenshot above shows the file location for the ubuntu.vhdx file and that the Attribute for the file has been changed to Read-Only.

 2. Show ‘sonofubuntu’ running as well as the very tiny difference disk attributes.
<img width="789" height="671" alt="image" src="https://github.com/user-attachments/assets/2c52edf7-deb5-4184-85a4-0040b6c73838" />

### VM Management Using PowerShell Commands

3. Stop sonofubuntu
<img width="688" height="157" alt="image" src="https://github.com/user-attachments/assets/35e1b6a3-12d0-4b86-b8fe-97f723c6222b" />

The screenshot above highlights the PowerShell command used to stop sonofubuntu, as well as a Get-VM command to show that sonofubuntu has successfully been turned off. The syntax of the command used to stop sonofubuntu is as follows:
```powershell
Stop-VM -Name <vm-name>
```

4. Take a checkpoint of sonofubuntu called snapshot1
<img width="648" height="105" alt="image" src="https://github.com/user-attachments/assets/75f4bd89-0e61-4322-b971-f66c9902b6a3" />

<img width="625" height="349" alt="image" src="https://github.com/user-attachments/assets/ee676185-19f6-4b84-a321-5200277de88f" />


The first screenshot above highlights the PowerShell command used to take a checkpoint of sonofubuntu. The second screenshot highlights the created snapshot in Hyper-V. The syntax of the checkpoint creation command is as follows:
```powershell
Get-VM -Name <vm-name> | Checkpoint-VM SnapshotName <snapshot-name>
```

5. Start sonofubuntu
<img width="681" height="158" alt="image" src="https://github.com/user-attachments/assets/f3109510-29ef-4604-9e75-78c970501791" />

The screenshot above shows the command used to start sonofubuntu and a Get-VM command to show that the state of the VM has been changed to running, thus confirming that the start command worked properly. The syntax for the start command is as follows:
```powershell
Start-VM -Name <vm-name>
```

6. Switch sonofubuntu to another network
<img width="679" height="280" alt="image" src="https://github.com/user-attachments/assets/bd917c67-37bc-4d32-9e11-7abb4660d71f" />

The screenshot above highlights the command used to switch sonofubuntu to the LAN-Internal network from the Hyper-V-WAN network. The first red box shows the command used to achieve this, while the second box shows that sonofubuntu has successfully be switched. 

Syntax for changing the network:
```powershell
Connect-VM-VMNetworkAdapter -VMName <vm-name> -SwitchName <switch-name>
```

Syntax for listing the VMs and their Switches
```powershell
Get-VMNetworkAdapter * | Select-Object VMName, SwitchName
```

7. Create Automation Script For Linked Clones
For this deliverable I made a Windows 11 VM to create linked clones of. Before making clones of the VM I started it up and sysprepped it. This was done by opening a command prompt and going to the Sysprep directory, ``` cd C:\Windows\System32\Sysprep ```. Once in the Sysprep directory I sysprepped the system by using the command ``` sysprep /generalize /shutdown /oobe ```. Once the VM was done fully shutting down I made a checkpoint of it and went to the vhds file location to make it read-only. After I was done with all of that I ran my script that can be found [Here](https://github.com/hayden-siok13/SYS-350-Enterprise-Virtualization/blob/main/LinkedCloneCreation.ps1). 


## Reflection
There was a few things I struggled with in this lab. When making my automated linked clone creation script I ran into a problem of the script trying to grab the checkpoint file which is a avhdx file and cannot be used to make a linked clone. I had to setup a work around for this so that it would follow the path of the parent all the way to the actual vhdx file. I also ran into the problem of making my script needlessly complicated with some error handling. I tried making my script do most of the work gathering the needed information to create a cloned vhdx and to create a new VM for the user. So the only thing the user would have to do is answer some prompts about which vm to select for cloning, the new clones name, and the path for where the clone will be saved to. For me personally I had an easier time creating this .ps1 script than I did the python script. I think the commands were easier to understand and piece together for Hyper-V and PowerShell. 
