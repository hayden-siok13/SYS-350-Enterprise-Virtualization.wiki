# Overview
The object of this lab is to add some complexity to our infrastructure before moving into nested virtualization and automation. Our goal is to build out additional VMs and do some virtual networking. This is being done to give our infrastructure depth for future labs. In this milestone we will create a MGMT and DMZ network in addition to the SYS350 LAN. A new ubuntu host will be added to MGMT and a web host into DMZ, as well as moving the already existing MGMT box into the MGMT network. The last thing we will do in this milestone is to add firewall rules to pfSense in order to ensure traffic is flowing where needed and blocking where not needed. 

## Deliverables
1. Video Link Here: [Milestone3](https://drive.google.com/file/d/1pP_rgXgWmJUJzZoYUrC9K9eqAwjRuHWo/view?usp=drive_link)


## Lab Procedure

### Adding New Virtual Networks
For this step of the lab I will be adding two new virtual networks, DMZ and MGMT. I will be connecting the adapters for these networks to my pfSense firewall and will assign each one a subnet/network, and assigning IPs from that network to the pfSense interface. 
- The first step I took was to add the new Virtual Switches on my VMware ESXI Host Client. This was done by going to the networking section of the ESXI Host. From there I navigated to the Virtual Switches tab, as shown here: <img width="299" height="157" alt="image" src="https://github.com/user-attachments/assets/0352311a-ccfd-4879-9e45-ace9d90afeff" />

On this page I selected "_Add standard virtual switch_". I did this twice adding a virtual switch for DMZ and MGMT. For both of these virtual switches I removed the uplink.   

- For the second step of the lab I had to create Port Groups that the newly created Virtual Switches would be connected to. This is done on the same networking page as the Virtual switches just under the "Port groups" tab. On this tab port groups can be added by selecting the "_Add port group_" option. 

- For the third step of the lab I went to my pfSense virtual machine on my ESXi host. I selected to edit and on the Edit settings page. I selected the option "_Add network adapter_". I did this twice, adding both DMZ and MGMT as network adapters on pfSense. 

### Setting IPs For New Networks
- The next step in this lab is to set up the new subnet/addresses for the newly created networks. This will be done through the pfSense system. The first thing to do in pfSense is to assign the interfaces. This will ask for the WAN and LAN to be assigned again. Assign them to the same interface they were assigned to before, then assign the two new interfaces to option 1 and option 2. Keep track of which interface correlates to what network is being set up. In my case DMZ was option 1 with MGMT being set to option 2. 
- After setting the interface, the next step was to assign IP address to the interface. This was done for both interfaces with each interface getting a unique IP. 

### Firewall Rules
For this milestone firewall rules need to be created to allow the MGMT and DMZ networks to communicate with the internet through the WAN. Rules also need to be created so that DMZ cannot interact with MGMT and the LAN. The rules can be created using the following rule schemes:

**MGMT to WAN Access**
- Action: Pass
- Interface: MGMT
- Address Family: IPv4
- Protocol: Any
- Source: MGMT net
- Destination: any

**DMZ to WAN Access**
- Action: Pass
- Interface: DMZ
- Address Family: IPv4
- Protocol: Any
- Source: DMZ net
- Destination: Any

**DMZ to LAN Rejection**
- Action: Block
- Interface: DMZ
- Address Family: IPv4
- Protocol: Any
- Source: DMZ net
- Destination: LAN net

**DMZ to MGMT Rejection**
- Action: Block
- Interface: DMZ
- Address Family: IPv4
- Protocol: Any
- Source: DMZ net
- Destination: MGMT net

 **Important Things to Note**

When making these firewall rules on pfSense the order of the rules plays a very important role. Especially when creating rules to block or reject connections. Those rules must come before any rules that allow passage through the firewall. If a blanket pass rule is created to allow all connections with other rules blocking the desired connections. The block rules need to be above the pass rule on the pfSense GUI. If the pass rule is above the block rules it will not block any connections as pfSense works it way down the rule list when handling connections. 

### Side Note to Adding Networks
All of the steps covered above such as assigning interfaces and giving those interfaces IP addresses can also all be done through the pfSense web-GUI. 

### New VM Creation
After the two interfaces were set and configured on pfSense the next step is to create the two new VMs. Another  MGMT VM and a VM that will host a web server. Both of these VMs will be xubuntu VMs. They will use the previously downloaded xubuntu ISO from datastore 2 for their installation. After that installation was completed they each were configured with their respective IP addresses. MGMT being on the 10.0.18.0 network and Web01 being on 10.0.19.0. 

### 