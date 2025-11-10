

Gaylor Lamand

Charles Robert

Hippolyte Amory

# 0. Network Diagram 

Here is a network diagram of our current infrastructure.
<img width="1452" alt="image" src="https://github.com/user-attachments/assets/4191bba0-80d6-40bb-b7df-a4f2f5f120d9" />


# 1. Setting up Proxmox And Pfsense
### 1.1 Connection to Proxmox
The Proxmox web interface can be accessed at: : _https://hyp-01.lab.ephec-ti.be_

After logging in, we are introduced to the main interface : 

<img width="2880" alt="image" src="https://github.com/user-attachments/assets/3c37f80a-eb04-4399-a612-2c16a1681c49" />


The first step is to change the default password for security reasons : 

<img width="240" alt="image" src="https://github.com/user-attachments/assets/349cd0bb-1cae-4353-9a4e-552e508d333b" />

# 1.2. Launching and configuring the pfSense VM

We launch the pfSense VM (fwns1301) from Proxmox and open its console to start the configuration.

- Configure the network interface as **STATIC**, with **no VLAN tagging**, IP address** 172.31.90.13/24**, default gateway **172.31.90.254**, and DNS server **172.31.90.254**.


<img width="723" alt="image" src="https://github.com/user-attachments/assets/6169e048-2b70-428a-bd1e-edc4a3e3a9b0" />


- Assign interface names, vtnet0 => WAN et vtnet1 => LAN

<img width="1310" alt="image" src="https://github.com/user-attachments/assets/99e863ad-8ec6-4df6-bd18-96c2d71ffe9b" />

- Set IP addresses for each interface:

Wan: **172.31.90.13/24**

<img width="723" alt="image" src="https://github.com/user-attachments/assets/7df9832f-f7d6-414b-a1d0-3e830f7e18a3" />

Lan: **172.31.80.213/24**

<img width="723" alt="image" src="https://github.com/user-attachments/assets/a14b884d-37a1-4680-bcb1-b9b667696354" />

## 1.3. Connecting to the Ephec Jump Server

We connect remotely to the jump server at: **193.190.65.82:33893**

<img width="805" alt="image" src="https://github.com/user-attachments/assets/ae0b876f-8726-4866-a13b-aedae8562d29" />

Then we log in with our credentials.

<img width="1702" alt="image" src="https://github.com/user-attachments/assets/c66a6890-3dde-4259-8323-57c7bb2ee6d3" />


## 2. Configuring the pfSense Firewall

We connect to the pfSense web interface using the LAN IP address we defined earlier: **172.31.80.213**

<img width="1665" alt="image" src="https://github.com/user-attachments/assets/66ebea06-a26c-42a8-aae4-38bc1cf94f40" />

Under Interfaces > Assignments > VLANs, we create a new VLAN (ID 130) and attach it to VMNet (OPT1).

<img width="2320" alt="image" src="https://github.com/user-attachments/assets/8a315fb1-b84c-420f-ac96-56f3ec11936a" />

After that, we go back to Interfaces > Assignments and add the newly created interface.

<img width="2268" alt="image" src="https://github.com/user-attachments/assets/594432d9-2f77-4e8c-afc9-6ab128417538" />


We click on the new interface to configure it : 
- E nable the interface 
- Assign IP address => 10.13.0.2/24

<img width="1193" alt="image" src="https://github.com/user-attachments/assets/7904368c-9a39-4e45-a728-5cbd96d6e4fc" />

Under Firewall > Rules > OPT2, we create a new rule to allow all traffic (any/any).

<img width="2277" alt="image" src="https://github.com/user-attachments/assets/2a40792c-60c9-4fdb-832c-c32a51b92c0b" />

<img width="1600" alt="image" src="https://github.com/user-attachments/assets/c2dc4cb8-2c8f-4711-a3b9-648b054a91f5" />

Under Services > DHCP Server > OPT2, we enable the DHCP server for this interface.

<img width="1584" alt="image" src="https://github.com/user-attachments/assets/93355646-a133-4e27-a198-c0ded2706b76" />

### 2.1 Connectivity test

From the pfSense console, we open the shell and test connectivity with a few pings:

- To the Internet : **8.8.8.8**

<img width="1852" alt="image" src="https://github.com/user-attachments/assets/37305640-5dae-4736-b339-554550b7706f" />

- To the LAN network

<img width="1840" alt="image" src="https://github.com/user-attachments/assets/7b028fac-0464-4a95-a1b5-8d70bb8e0693" />

# 3. Installing the VM hyps1301

From Proxmox, we launch the hyps1301 VM and open its console. 

Here are the installation steps for Proxmox (hyps1301):

- Disk size: 8 GiB

<img width="2674" alt="image" src="https://github.com/user-attachments/assets/c4eea0bf-9d5a-4768-91d9-94a5e8fac7f5" />

- Root password and email address (for system notifications)

<img width="2684" alt="image" src="https://github.com/user-attachments/assets/a6183369-acf7-4974-b854-2dd11ddbcf5f" />

- Network configuration => Interface: ens18 (management interface), Hostname (FQDN): hyps1301.lab.ephec-ti.be, IP address: 172.31.80.13/24, Gateway and DNS server: 172.31.80.254

<img width="2316" alt="image" src="https://github.com/user-attachments/assets/fef232ce-ae90-4a3f-b1b2-f3056ad25cd1" />

- Finally, review the installation summary before proceeding.

<img width="2343" alt="image" src="https://github.com/user-attachments/assets/0ca31df4-a886-485d-a1b1-136041432ba4" />























