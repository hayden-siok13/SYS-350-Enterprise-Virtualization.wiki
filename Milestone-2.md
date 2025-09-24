# Overview
The objectives of this milestone are to 

## Deliverables
1. SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4.  With session showing the logged in user, their primary ad groups, and the A records for the primary zone
<img width="655" height="371" alt="image" src="https://github.com/user-attachments/assets/d8f5cfc8-9ff9-47b5-bc8e-f0061f262378" />

2. 

## Notes

## Lab Procedure

###Creating the VM

- To start of this milestone, we went to our ESXi Host Client and added to ISOs to our datastore2. The ISOs that were added to the datastore were WinServer 19 (server eval) and VCSA. These were installed by going to Storage selecting the desired datastore, in this case datastore2. In data store2 chose ISOs then proceed to select Upload. This will open File Explorer where the desired ISOs can be selected and uploaded. These ISOs were found using this file path: X:\ISOs\F25\SYS350. 
- After the ISOs were installed the next step was to set up an ADDS Server. To set this up we needed to create a new windows VM to install the WinServer 19 on. The process for creating this will be shown through the following screenshots:

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/562e2299-2932-45b2-867a-878679795ce0" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/51ab5908-9b56-4046-b8e9-610b3d035d1c" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/6b68c404-c069-4908-a34f-e8ec7c8bf1b0" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/eeed4fab-8690-4d3a-bc35-6e7617a2c135" />

- The images above walk through the steps of creating the VM in the ESXi client host. There is one error in the screenshot directly above this one. The VM should start with being set up on the VM Network and not on the 350-Internal. After going through with the VM creation procedure, the next step is to do some basic setup on the system that way it is ready to be syspreped. 

### Sysprep Configurations

- After the VM is created launch a console for the VM as the Sysprep steps will happen on the VM itself. When the VM first launches it will ask for an Admin password to be set. DO NOT and I repeat DO NOT set an Admin password. As this system is being prepared for deployment through sysprep we do not want all of the deployed systems to already have an admin password. To skip this admin password process press ctrl+shift+f3. This is being skipped to have a clean Base snapshot, while still being able to configure some settings and syspreping the system. Doing this will bring up a OOBEsysprep pop-up, this can be ignored for now. 




# Screenshots

<img width="671" height="674" alt="image" src="https://github.com/user-attachments/assets/f026ae7e-2fd3-4b5e-8940-59270bec7456" />


