# Overview:
The objectives of this milestone are to begin working with virtual templates in the form of an OVA files that we import as well as some templates we will create ourselves. A Template is a FULL copy of a virtual machine that can stand alone. It can be customized to receive pre configured parameters. This milestone will have two parts. The first part will be nesting ESXi hosts as VMs on our existing ESXi physical host (super24). Part two will be creating and using Templates for Ubuntu 22.04 and Rocky 8. 

# Deliverables
1. A screenshot showing the A records for nested 1-3

<img width="849" height="305" alt="image" src="https://github.com/user-attachments/assets/19bae001-25c4-4b6c-8bf1-8e63405ff5b9" />

2. Screenshot that shows 4 hypervisors (the nested ones are virtual)
<img width="260" height="258" alt="image" src="https://github.com/user-attachments/assets/640e4640-ffb7-490d-b02e-7d9a11158925" />

3. Screenshot of the successful deployment shown in the vCenter Task Console
<img width="1045" height="626" alt="image" src="https://github.com/user-attachments/assets/90805286-8f16-4003-afd6-3225316c43f6" />

4. Screenshot of the cloning task as well as the vm powered on with an IP address matching the one that I gave it during creation
<img width="911" height="529" alt="image" src="https://github.com/user-attachments/assets/90a5e29e-2177-464a-b324-19d0444bc6eb" />
<img width="666" height="459" alt="image" src="https://github.com/user-attachments/assets/c20bae15-8c85-430f-87c5-d9e7a7f2e044" />


## Part One: Nested Virtualization
### Step 1: DNS Entries on Domain Controller
The first steps taken in part one were to create DNS A Records and PTR Records for nested1, nested2, and nested3. This was done using the domain controller through DNS management. The IP addresses given for each A Record are 10.0.17.20, 10.0.17.30, and 10.0.17.40 respectively. This can be done by going to DNS Manager on the domain controller. Once there going to the forward lookup zone for the domain. Right clicking on the domain and selecting to add a new host. Add a new host for each nested, and remember to check the box for creating the associated PTR record. After creating all three go to the Reverse lookup zone and refresh to make sure that the PTR records were also properly created.
### Step 2: ESXi Auto-Start
The next step was to make sure that the VMs pf, mgmt1, ad, and vCenter autostart in that exact order. This was done by doing the following steps:
- Going to the ESXi web console
- Going to "Actions" for each of the VMs and enabling autostart. **Make sure this is done in the order listed.**
- Then to go to Host>Manage>System>Autostart
- Once there go to "Edit Settings" in that menu select to enable autostart and save.
- In the Virtual Machine list verify that the autostart order is correct.
### Step 3: ESXi Virtual Appliances
This step will cover installing ESXi as a Virtual Machine, which is a method called Nested Virtualization. This is being done only to demonstrate what managing multiple hypervisors would look like. In production, please use real hardware where possible. To do this step the ESXi appliance will be installed using a OVA template. There is a slight dilemma here as the OVF can only be deployed through vCenter's UI. This is a problem in this environment as vCenter is only accessible through the mgmt-01 VM. This means the OVA file will need to be uploaded to mgmt-01. As it is right now the OVA file is a local file on the workstation. However there is a simple work around for this issue. On the ESXi Host Client navigate to the datastore (in this environment datastore2) and upload the OVA file from the workstation to the data store. Once that is done go to the mgmt-01 VM, navigate to the data store in vCenter and download the OVA file from the datastore to mgmt-01. Now go to "Deploy from OVA" and choose the local file. Go through the installation process filling out the necessary information. Each should be named nested1, nested2, and nested3. When at the Select Storage step **Remember to Thin Provision**. Set a root password or use SSH keys if that is set up. 

In order to make the nested virtual networking work some tweaks will need to be made in the vSwitch setting for 350-Internal. Going to Networking > 350-Internal > Edit Settings > Security. In security select Override for both Promiscuous mode and Forged transmits. After this is complete the nesteds can be added to the SYS350 datacenter. 
## Part 2: Templates
### Part 1: DHCP Setup
For my environment I decided to try something new and configure DHCP on my pfSense firewall instead of on AD. This was done by going to the pfSense web-interface, from there selecting Services will bring up a drop down. In that drop down going to "DHCP Server" will allow for the enabling and configuration of the DHCP Server on the firewall.  Before enabling take note of the network selected on the upper left hand side of the screen. For this milestone I am setting the DHCP Server up on the LAN. After selecting the LAN network I could then enable and configure the server. The configurations that I set for the DHCP Server are as follows.

Range: 10.0.17.50-10.0.17.240 (Intentionally left out some outside of range for static addresses)

DNS Servers: 10.0.17.4

Domain Name: siok.local

Default Lease Time: 86400 seconds (24 hours)

Maximum Lease Time: 172800 (48 hours)

I set the default lease time to a day to reduce the amount of churn the DHCP server needs to do and because the network should be relatively stable. 
### Part 2: Creating VMs for templating
The second part of this milestone were to create two different VM Templates. These templates were to be of two different Linux operation systems of our choosing. For these two operating systems I went with Ubuntu for the first one and Rocky for the second one. To create these VMs I downloaded an ISO for each one and uploaded it to datastore2. Once the ISOs were on the datastore I went through the process of adding two new VMs. Giving them host names, selecting where they will be stored, allocating ram, setting the storage, selecting to thin provision, and adding the ISO to the CD/ROM. Once they were created I powered them on and went through the installation and set up of their respective operating systems. For each VM I set up a Deployer account with a password. On both VMs I installed VM-tools and perl. The commands used to install these on each machine were as follows:

Ubuntu:
- ```sudo apt install open-vm-tools```
- ```sudo systemctl enable vmtoolsd```
- ```sudo apt install perl```

Linux: 
- ```sudo dnf install open-vm-tools```
- ```sudo systemctl enable vmtoolsd```
- ```sudo dnf update 'perl*'```

Once those were installed I restarted both VMs. After the VMs were restarted I then shut them down, and took a snapshot of each named based. 

### Step 3: Conversion of VM to a Template
In vCenter it is fairly easy to turn a VM into a template. Navigating to the VM in inventory, select the VM and right click on it. Doing so will bring up a selection of options. In this will be an option for "Template" under that is the "Convert to Template" option, select this to turn the VM into a template. After the templates were created a VM Customization Specification needed to be created for each. This is done to use when creating VMs using the templates. VM Customization Specifications can be found under the hamburger menu on the upper left hand side of vCenter. From there go to "Policies and Profiles" > "VM Customization Specifications". Once there the specifications can be made. A specification was added for each of the VMs turned into a template. Resulting in a Ubuntu Specification and a Rocky Specification. 