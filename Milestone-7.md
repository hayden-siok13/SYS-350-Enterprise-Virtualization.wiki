# Linked Clones and Automation

## Objective
The objective of this milestone is to 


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
Stop-VM -Name sonofubuntu
```

4. Take a checkpoint of sonofubuntu called snapshot1
<img width="648" height="105" alt="image" src="https://github.com/user-attachments/assets/75f4bd89-0e61-4322-b971-f66c9902b6a3" />

<img width="625" height="349" alt="image" src="https://github.com/user-attachments/assets/ee676185-19f6-4b84-a321-5200277de88f" />


The first screenshot above highlights the PowerShell command used to take a checkpoint of sonofubuntu. The second screenshot highlights the created snapshot in Hyper-V. The syntax of the checkpoint creation command is as follows:
```powershell
Get-VM -Name sonofubuntu | Checkpoint-VM SnapshotName snapshot1
```

5. 