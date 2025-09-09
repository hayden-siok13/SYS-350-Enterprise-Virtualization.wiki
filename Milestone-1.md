# Overview
The purpose of this milestone is to



## Deliverables
1. Screenshot showing successful login to my ESXi host:
<img width="623" height="384.5" alt="Screenshot 2025-09-03 104920" src="https://github.com/user-attachments/assets/d40f29a6-8f8f-4374-9289-d8c18363910c" />  

2. Screenshot showing my two datastores, where the second one has a directory of two iso files:

3. Screenshot showing my virtual switch and associated port group:

4. Screenshot from my mgmt1 box showing my 10.0.17.0/24 address as well as my successful ping to an internet host:




## Notes

### Lab Procedure
- To start off this process we downloaded a VMWare ESXi installer onto a USB. From there we put the USB into our SuperMicro server to download and install the VMWare ESXi. 
- From there we opened a web browser and entered the IP address of our IPMI for our SuperMicro Server. This opened a landing page for our SuperMicro. The page looks like this: 

<img width="623" height="384.5" alt="Screenshot 2025-09-09 152326" src="https://github.com/user-attachments/assets/e9992a72-5238-46b4-896e-446e18dd4f72" />

- Logging into the page is to control the SuperMicro. The page gives all of the information about it, allowing one to run server health checks, diagnostics, perform maintenance, and a slew of other things. The landing page after logging in looks as follows:

<img width="623" height="384.5" alt="image" src="https://github.com/user-attachments/assets/c895a2f8-f05b-4831-9b91-98c82cb963d1" />


- For the purpose of this lab we need this page for remote access to the console, as that is what we will use to select the VMWare ESXI installer when booting up our SuperMicro. The console is also needed to configure the network adapters. Launching the console through Remote Control > iKVM/HTML5. This will bring up the console, of the SuperMico that should be booting. While it is booting pressing f11 a few times will bring up boot options. From there selecting the USB with VMWare ESXI will install it. Choose a storage for the install and proceed with the install, restarting if necessary. Once that is done it should look like  the following image:

<img width="807" height="610" alt="Screenshot 2025-09-03 101440" src="https://github.com/user-attachments/assets/1c7bbd8c-c669-4793-a72c-5162a5270b06" />

- From there F2 will bring up configuration options. 




### These screenshots below are not in the correct order or place on this page(note to self)




<img width="623" height="384.5" alt="Screenshot 2025-09-03 102735" src="https://github.com/user-attachments/assets/7fefadad-cad0-4c7f-99c9-f2cbfb5f0f33" />

<img width="623" height="384.5" alt="Screenshot 2025-09-03 102803" src="https://github.com/user-attachments/assets/13a966ee-e567-417f-8705-d4509a9bc6eb" />

<img width="623" height="384.5" alt="Screenshot 2025-09-03 103134" src="https://github.com/user-attachments/assets/aa1d5dd0-b865-4a8b-afd4-4a4f861420dc" />

<img width="623" height="384.5" alt="Screenshot 2025-09-03 103350" src="https://github.com/user-attachments/assets/e1e4c64a-6339-47a7-91b2-620bd847c777" />




- thin provision your vms -this is a note to myself