Gaylor Lamand

Charles Robert

Hippolyte Amory

# 1. Prerequisite
We resolved the storage issue by wiping and removing the previous ZFS pool from both disks, and then creating new directory-type storage on each hypervisor as well as at the datacenter level.”

<img width="327" height="226" alt="image" src="https://github.com/user-attachments/assets/82689b13-a7d0-4ae8-a52c-ef9dfa8e1597" />


We will create two new VLAN subnets :

- Vlan 131 : ```10.13.1.0/24```
- Vlan 132 : ```10.13.2.0/24```

These VLANs are configured on both pfSense and Proxmox, with DHCP enabled and an ```allow any any``` firewall rule in place

# 2. Windows VM installations 

We download the ISO image : 

<img width="560" alt="image" src="https://github.com/user-attachments/assets/ef820d1d-32a8-4498-aa87-63d0071f5e92" />


We will create two new VMs using these configuration : 
- OS : Windows Server 2025
- Disk : 50GB (virtio-scsi-single)
- Network: VirtIO - VLAN 131

We had to install the driver in order to detect the disk. The network (```NetKVM```) and memory management (```Balloon```) drivers were also installed.

### 2.1 Server configuration

For the server configuration, we changed the computer name (```dcss1301```) and assigned a static IP address :
- IP : ```10.13.1.1```
- Mask : ```255.255.255.0```
- gateway: ```10.13.1.254```
- DNS : ```10.13.1.254```

We used Windows Update to install the System updates and the missing drivers were installed through the Device Manager using the ```VirtIO ISO```.

We add the following role with the ```Server Manager```

- Active Directory Domain Services (AD DS)
- File Server
- DHCP Server
- DNS Server

Once the roles were installed, the server was promoted to a domain controller. The ‘Add a new forest’ option was selected, and the root domain name (FQDN) was set to ```groupe-13.lab``` The forest functional level was kept at Windows Server 2025, and a DSRM (Directory Services Restore Mode) password was configured. All other settings, including the NetBIOS name and file paths, were left at their default values

<img width="1695" alt="image" src="https://github.com/user-attachments/assets/3d0cb6c9-f24f-4ff5-834c-280682e7f8e0" />

<img width="1034" alt="image" src="https://github.com/user-attachments/assets/7411edf6-98e7-45bf-b0db-4416cfe0d57b" />



# 3. Managing AD with the ADUC Console

The Active Directory Users and Computers (ADUC) console was used to organize the basic structure of the domain. Three Organizational Units ```AD_users```, ```AD_groups```, and ```AD_computers``` were created at the root of the domain. A new user named "Marc" was added to the ```AD_users OU```, and a new security group called students was created in the ```AD_groups OU```. Finally, the user "charles" was added as a member of the students group.

<img width="813" alt="image" src="https://github.com/user-attachments/assets/dde5a33f-6952-4d72-bad7-6da10f4d041a" />


# 4. Client Workstation Deployment and Domain Integration

A second Windows Server 2025 VM was deployed to act as the client machine and connected to ```VLAN 132```. Its installation and ```VirtIO``` driver setup were carried out in the same way as on the server.
To integrate this client into the ```groupe-13.lab domain```, its network settings were adjusted so that the domain controller at ```10.13.1.1``` served as the primary DNS server. The domain join was then performed through the System Properties menu Change, using the credentials of a domain administrator. Once the system rebooted, the client successfully joined the domain.

# 5. Group Policy Objects (GPO)
We first create a GPO in the ```Group Policy Management Terminal``` : 
- name : Unified Domain Policy
- root domain : groupe-13.lab.

Then we enable ```Password must meet complexity requirements```, and set the ```Minimum password length``` to 15 characters

We will authorize RDP access for the "Students" group, allowing them to connect remotely by granting them the right to log on through ```Remote Desktop Services``` and Authorize the RDP trafic on ```port 3389```.
