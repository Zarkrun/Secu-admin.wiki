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




