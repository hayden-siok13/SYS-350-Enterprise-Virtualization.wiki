# Overview
The purpose of this milestone is to install ESXi 8x on our provided MicroServer. On this server we are then to deploy basic services such as networking, firewall, and a management virtual machine. For this milestone we are using the VMWare ESXi host client. 



## Deliverables
1. Screenshot showing successful login to my ESXi host:
<img width="623" height="384.5" alt="Screenshot 2025-09-03 104920" src="https://github.com/user-attachments/assets/d40f29a6-8f8f-4374-9289-d8c18363910c" />  

2. Screenshot showing my two datastores, where the second one has a directory of two iso files:

<img width="623" height="384.5" alt="Screenshot 2025-09-09 175727" src="https://github.com/user-attachments/assets/6dc1eb1d-aac0-45f5-a33d-42b8917a01e1" />

3. Screenshot showing my virtual switch and associated port group:
<img width="513.5" height="244.5" alt="image" src="https://github.com/user-attachments/assets/e26fc4e9-159c-4b55-980e-55f045f9c4f2" />


4. Screenshot from my mgmt1 box showing my 10.0.17.0/24 address as well as my successful ping to an internet host:
<img width="623" height="384.5" alt="image" src="https://github.com/user-attachments/assets/c2b25c13-3a33-45f4-a395-cb944a53f698" />




## Notes

### Lab Procedure
- To start off this process we downloaded a VMWare ESXi installer onto a USB. From there we put the USB into our SuperMicro server to download and install the VMWare ESXi. 
- From there we opened a web browser and entered the IP address of our IPMI for our SuperMicro Server. This opened a landing page for our SuperMicro. The page looks like this: 

<img width="623" height="384.5" alt="Screenshot 2025-09-09 152326" src="https://github.com/user-attachments/assets/e9992a72-5238-46b4-896e-446e18dd4f72" />

- Logging into the page is to control the SuperMicro. The page gives all of the information about it, allowing one to run server health checks, diagnostics, perform maintenance, and a slew of other things. The landing page after logging in looks as follows:

<img width="623" height="384.5" alt="image" src="https://github.com/user-attachments/assets/c895a2f8-f05b-4831-9b91-98c82cb963d1" />


- For the purpose of this lab we need this page for remote access to the console, as that is what we will use to select the VMWare ESXI installer when booting up our SuperMicro. The console is also needed to configure the network adapters. Launching the console through Remote Control > iKVM/HTML5. This will bring up the console, of the SuperMico that should be booting. While it is booting pressing f11 a few times will bring up boot options. From there selecting the USB with VMWare ESXI will install it. Choose a storage for the install and proceed with the install, restarting if necessary. Once that is done it should look like  the following image:

<img width="623" height="384.5" alt="Screenshot 2025-09-03 101440" src="https://github.com/user-attachments/assets/1c7bbd8c-c669-4793-a72c-5162a5270b06" />

- From there F2 will bring up a system configuration page. This is where we we will set a password for the root account and set up the network adapters. 

<img width="623" height="384.5" alt="Screenshot 2025-09-09 171230" src="https://github.com/user-attachments/assets/d8caf611-e2e1-4bac-a5da-7012037679cd" />

- Selecting the first option on this page will start the process to setting the password for the root account. After setting the password for the root account. Move on to configuring the network adapters by Selecting the Configure Management Network option. The following set of screenshots will cover the steps taken for this lab to configure the network. 

<img width="623" height="384.5" alt="Screenshot 2025-09-03 102735" src="https://github.com/user-attachments/assets/7fefadad-cad0-4c7f-99c9-f2cbfb5f0f33" />

<img width="623" height="384.5" alt="Screenshot 2025-09-03 103134" src="https://github.com/user-attachments/assets/aa1d5dd0-b865-4a8b-afd4-4a4f861420dc" />

<img width="623" height="384.5" alt="Screenshot 2025-09-03 103350" src="https://github.com/user-attachments/assets/e1e4c64a-6339-47a7-91b2-620bd847c777" />

- Once the network has been configured we can move on to working in VMWare and setting up our VMs and firewall. This can be done by going to the IPv4 address that the SuperMicro was set to. 

### Issues I Ran Into
- An issue I had run into came when altering the vSwitches. For this lab we are asked to create a new vSwitch and get rid of the Uplink for that newly created vSwitch. The problem I created was missing the step to create a new vSwitch before I got rid of the Uplink. Meaning I got rid of the Uplink for the already existing vSwitch0. This pre existing vSwitch is what is allowing me to connect to the ESXi host IP address. Deleting this Uplink removes the ability for the IP address to connect to the internet. Thus crashing the ESXi host that I am currently on, as it no longer has access to the internet. With no connection to the internet I could no longer change or edit any of the ESXI host configurations as the page would not load. To fix this issue I had to go back to my SuperMicro's console, and going to Network Restore Options. In Network Restore Options selecting and going through with Restore Network Settings will restore the network settings to default. After doing this I had to go through and reconfigure the IPv4 address, Gateway, and DNS. After doing this I was then able to access my ESXi host through the internet again, with the Uplink being back on vSwitch0. 










# Screenshots




<img width="1100" height="769" alt="Screenshot 2025-09-10 103837" src="https://github.com/user-attachments/assets/276ab585-46ad-41c9-8ee5-400c51d78ea5" />
<img width="937" height="591" alt="image" src="https://github.com/user-attachments/assets/8732f1f7-9375-475e-a5c1-26f153fee19f" />
<img width="937" height="593" alt="image" src="https://github.com/user-attachments/assets/4d8a9822-92cd-4f50-94a7-8ef3fe163285" />
<img width="937" height="594" alt="image" src="https://github.com/user-attachments/assets/bfde251b-9d64-480b-a4df-eac2e8b85c18" />
<img width="939" height="594" alt="image" src="https://github.com/user-attachments/assets/bd071a3a-ce4f-4fc7-93b5-a2d15a873d7c" />
<img width="797" height="620" alt="image" src="https://github.com/user-attachments/assets/f9befb21-c1eb-4203-9236-9678b490ea34" />
<img width="936" height="592" alt="image" src="https://github.com/user-attachments/assets/7bf7f42c-36ba-460f-9dd2-8a218e8c29a7" />
