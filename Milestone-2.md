# Overview
The objectives of this milestone are to 

## Deliverables
1.

## Notes

### Lab Procedure
- To start of this milestone, we went to our ESXi Host Client and added to ISOs to our datastore2. The ISOs that were added to the datastore were WinServer 19 (server eval) and VCSA. These were installed by going to Storage selecting the desired datastore, in this case datastore2. In data store2 chose ISOs then proceed to select Upload. This will open File Explorer where the desired ISOs can be selected and uploaded. These ISOs were found using this file path: X:\ISOs\F25\SYS350. 
- After the ISOs were installed the next step was to set up an ADDS Server. To set this up we needed to create a new windows VM to install the WinServer 19 on. The process for creating this will be shown through the following screenshots:

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/562e2299-2932-45b2-867a-878679795ce0" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/51ab5908-9b56-4046-b8e9-610b3d035d1c" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/6b68c404-c069-4908-a34f-e8ec7c8bf1b0" />

<img width="468" height="296" alt="image" src="https://github.com/user-attachments/assets/eeed4fab-8690-4d3a-bc35-6e7617a2c135" />

- The images above walk through the steps of creating the VM in the ESXi client host. There is one error in the screenshot directly above this one. The VM should start with being set up on the VM Network and not on the 350-Internal. After going through with the VM creation procedure, the next step is to do some basic setup on the system that way it is ready to be syspreped. 
