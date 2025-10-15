# Overview:
The objectives of this milestone are to begin working with virtual templates in the form of an OVA files that we import as well as some templates we will create ourselves. A Template is a FULL copy of a virtual machine that can stand alone. It can be customized to receive pre configured parameters. This milestone will have two parts. The first part will be nesting ESXi hosts as VMs on our existing ESXi physical host (super24). Part two will be creating and using Templates for Ubuntu 22.04 and Rocky 8. 

# Deliverables
1. A screenshot showing the A records for nested 1-3

<img width="849" height="305" alt="image" src="https://github.com/user-attachments/assets/19bae001-25c4-4b6c-8bf1-8e63405ff5b9" />

2. Screenshot that shows 4 hypervisors (the nested ones are virtual)
<img width="260" height="258" alt="image" src="https://github.com/user-attachments/assets/640e4640-ffb7-490d-b02e-7d9a11158925" />



## Part One
The first steps taken in part one were to create DNS A Records and PTR Records for nested1, nested2, and nested3. This was done using the domain controller through DNS management. The IP addresses given for each A Record are 10.0.17.20, 10.0.17.30, and 10.0.17.40 respectively. 



## DHCP Setup
For my environment I decided to try something new and configure DHCP on my pfSense firewall instead of on AD. This was done by going to the pfSense web-interface and going to 