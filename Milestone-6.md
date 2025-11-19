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

- How Hyper-V and Management Tools were installed?

- How WAC was installed?

- How my Hyper-V Networks were configured?

- How my firewall of choice was created and configured?
The firewall that I choose to use was pfSense. 





# Notes:

## pfSense Issue
Pfsense firewall was giving issues with booting. It was booting to the shell for unknown reasons. The work around for this was to enter into the shell and then exit from the shell. After doing this pfsense would boot normally. 

## Hyper-V VM Creation Issues
The issue I had here was a self-inflicted issue because I was not paying attention to the VM creation options in Hyper-V. When trying to create my Windows 11 Hyper-V VM I kept trying to create the VM from an ISO. This kept causing failures and preventing my VM from being able to boot. When trying to trouble shoot I went back and looked closely at the download provided to us for the VM. This is when I realized that what was provided to us was not an ISO but a hard drive image. This meant that in the creation process I had to choose to boot from a hard drive and not a ISO. Making this change when trying to create the VM again fixed the issue, and I was able to create and boot the VM. 