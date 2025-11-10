Gaylor Lamand

Charles Robert

Hippolyte Amory

# Lab 2 – Proxmox Cluster and Shared Storage

## 1. Second Hypervisor Installation  
The second Proxmox hypervisor is installed on hyp-03, following the same procedures as during Lab 1. We assign the same ip ass the first one just add 100 to the last octet. 
<!-- Screenshot suggestion: Proxmox installation summary; network configuration page with hyp-03 IP; first login screen to Proxmox interface on hyp-03 -->

## 2. Network Configuration on hyp-03  
We create the bridge for the migration :
- `san` bridge with IP xxx.xxx.xxx.xxx/24, MTU set to 9000, connected to the SAN network interface.
- `migration` bridge with IP xxx.xxx.xxx.xxx/24, connected to the migration network interface.
- `vmNet` bridge without an IP address, VLAN aware enabled, connected to the VM network interface.


<!-- Screenshot suggestion: Proxmox Network page showing all bridges; outputs showing MAC addresses matched to interfaces; bridge configurations -->

## 3. Proxmox Repository Configuration  
We modify `/etc/apt/sources.list.d/pve-enterprise.list` on hyp-03 to disable the enterprise repository and add the no-subscription repository so that updates can be received without a subscription license. We can also run apt udpate and apt ugrade.  
<!-- Screenshot suggestion: Edited repository list file; terminal output from apt update and upgrade -->

## 4. Create the Cluster on hyp-03  
On hyp-03, we go to Datacenter > Cluster and create the cluster. We name it `cluster-13` to match our group number. We use the migration bridge as the cluster network. We save the Join Information for adding cluster nodes later if needed.  
<!-- Screenshot suggestion: "Create Cluster" dialogue filled with cluster name and network -->

## 5. Configure the Migration Network  
In Datacenter > Options > Migration Settings, we set the migration network subnet to xxx.xxx.xxx.xxx/24 to segregate live migration traffic from other management traffic.  
<!-- Screenshot suggestion: Migration Settings screen showing configured subnet -->

## 6. Configure Shared SAN Storage  
We add shared iSCSI storage under Datacenter > Storage > Add > iSCSI, using the SAN storage portal IP xxx.xxx.xxx.xxx. We set this storage to be accessible by all nodes and select the LUN corresponding to our group.  
We add a logical volume manager (LVM) storage on top of the iSCSI storage, assigning the correct volume group, enabling "Shared" access, and applying to all nodes.

This will allow both nodes to share VM disk storage and enable live migration without disk copying.  
<!-- Screenshot suggestion: Add iSCSI storage form; LVM storage creation with shared option checked; overview of storage in the Datacenter -->

<!--
## 7. Validate with Live Migration  
We verify network connectivity between our Debian VMs on the cluster by ping. We initiate a live migration from hyp-03 to another node from the Proxmox GUI. Select the shared LVM storage as the disk location to avoid disk copying.
-->
  
<!-- Screenshot suggestion: Terminal showing ping during migration; migration progress window; VM console on target node -->
