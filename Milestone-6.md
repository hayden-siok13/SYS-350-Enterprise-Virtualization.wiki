# Overview
The goals of this milestone are to install and configure a simple enterprise network using Hyper-V. 

# Deliverables
1. Screenshot showing Server Manager's Local Server Configurations
<img width="710" height="517" alt="image" src="https://github.com/user-attachments/assets/d97ad068-9e33-4d58-aa9e-43671cbbe800" />

2. Screenshot illustrating that I have installed WAC and its extensions.
<img width="297" height="604" alt="image" src="https://github.com/user-attachments/assets/bbd2ad35-d3b2-43be-8e9b-fbc502b5e164" />

3. A screenshot that shows your Windows 11 Host pinging google.com via the gateway.  Note the 10.0.5.x address of the Windows 11 host.
<img width="620" height="492" alt="image" src="https://github.com/user-attachments/assets/a6d01a25-d74c-4613-922d-4e66e3559ae3" />


4. Questions/Answers
- How I imported and Configured my Windows 11 Host
I imported my windows 11 host by going to the X drive on the cyber.local network, and downloading the Windows 11 host from there to my host system. From there using Rufus I put the Windows 2019 Server EVAL onto a USB. I then deleted all previous ESXi partitions from my server. Once that was complete I plugged the USB into my SuperMicro and installed the Windows 2019 Server EVAL onto my Micro. For configuration of the Windows 11 Host I set the IP address to the assigned 192.168.3.224. Once my Windows system booted up and I was able to login I had to go into Change Network Adapters and disable all of the Ethernet ports besides the one active Ethernet port. In my case this was ETH8. Due to having a second partition from the previous labs I went into Disk Management and configured a second partition to be used for ISOs, Templates, and VM Storage. 
- How Hyper-V and Management Tools were installed?
Hyper-V and Management Tools were all installed through Windows Server Manager. By going into Windows Server Manager from there in the top right select the _Manage_ menu, in that drop down menu select _Add Roles and Features_. Click next on the before you begin screen, select _Role-based or feature-based installation_ and then next again. From the server pool page select the desired server, in this case it was the Windows Server, next again. ON the Roles page navigate to _Hyper-V_ and select the box next to it. This will bring up a popup asking to add required features, select _Add Features_ and next. Skipping the Hyper-V settings for now select next, and then on the last page select _Install_. This will install Hyper-V on the Windows 11 Server, a restart may be required once installation has finished. If _Include Management Tools_ was not selected when adding the previous role, it can be installed by going to _Add roles and features_ again. Next through all of the pages with the same selections until getting to the _Server Roles_, select next here as nothing will be selected on this page this time. Now at the _Features_ page expand the _Role Administration Tools_ and select the management tools that are needed. To install all of them select the box next to _Role Administration Tools_. Once done select Next until this installation page where selecting to Install. 
- How WAC was installed?
WAC can be installed by either going to the link [Here](https://aka.ms/WACDownload) or by using wget from a PowerShell terminal. I used the link to download WAC. After it was installed WAC was accessible using the web browser on my workstation. 
- How my Hyper-V Networks were configured?
My Hyper-V networks were configured by going into Server Manager -> Tools -> Hyper-V Manager. From there selecting the Hyper-V host in the left side pane. After selecting that in the right hand Actions pane select _Virtual Switch Manager_. Select the type of switch to be created, for this assignment both an External and Internal switch were created. The External was given the name Hyper-V WAN and I selected the only physical Network adapter option for it to bind to. I only had one bind option because I disabled all of the other adapters previously when setting up the Windows 11 Host. VLANs were not configured for either one. For the Internal switch it was given the name LAN-Internal. 
- How my firewall of choice was created and configured?
The firewall that I choose to use was pfSense. I created this firewall by making a new VM in Hyper-V using a pfSense ISO provided to us through the X drive. Once pfSense was up and running I went in and assigned the WAN and LAN interfaces as well as setting an IP address for the WAN and LAN. Once that was done I could then finish the setup process by going to the LAN IP address on a browser and finishing the firewall configuration steps there. I set up a DHCP server on my firewall. 





# Notes:

## pfSense Issue
Pfsense firewall was giving issues with booting. It was booting to the shell for unknown reasons. The work around for this was to enter into the shell and then exit from the shell. After doing this pfsense would boot normally. 

## Hyper-V VM Creation Issues
The issue I had here was a self-inflicted issue because I was not paying attention to the VM creation options in Hyper-V. When trying to create my Windows 11 Hyper-V VM I kept trying to create the VM from an ISO. This kept causing failures and preventing my VM from being able to boot. When trying to trouble shoot I went back and looked closely at the download provided to us for the VM. This is when I realized that what was provided to us was not an ISO but a hard drive image. This meant that in the creation process I had to choose to boot from a hard drive and not a ISO. Making this change when trying to create the VM again fixed the issue, and I was able to create and boot the VM. 