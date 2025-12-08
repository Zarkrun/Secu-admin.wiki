Gaylor Lamand

Charles Robert

Hippolyte Amory

# 1. Installing LibreNMS ( Proxmox LXC Container )

Open the terminal on your proxmox node and run this command ```-c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/ct/librenms.sh)"``` and follow the wizard setup.

It will automatically install NGINX, MariaDB, PHP and SNMP library.

# 2. Configuring SNMP

We will need to update and install SNMP on each proxmox : ```apt update && apt install snmpd -y```
Then we will need to make the following changement : ```nano /etc/snmp/snmpd.conf```

```bash 
# agentAddress  udp:127.0.0.1:161
agentAddress udp:161
```

then add this line ```rocommunity public <IP_LibreNMS>```

Save the file and restart the service : ```systemctl restart snmpd```

# 3. pfSense Firewall Configuration

Since LibreNMS is behind pfSense, you must allow monitoring traffic to reach the Proxmox nodes.

Network Traffic to Allow : 

- **SNMP (UDP 161)**

- **Ping (ICMP)**

Firewall Rules (Firewall > Rules)

Add the following rules on the interface used by LibreNMS :

- **Pass / UDP / Source: LibreNMS IP or Alias / Destination: Proxmox Nodes IP or Alias / Port: 161 / Description: SNMP Monitoring**

- **Pass / ICMP / Source: LibreNMS IP or Alias / Destination: Proxmox Nodes IP or Alias / Description: Ping Monitoring**

You can also create an alias containing the IPs of the Proxmox nodes to simplify rule management.

# 4. Adding Hosts in LibreNMS

In the web interface of LibreNMS.
```Devices``` => ```Add Device``` => Hostname: IP of the Proxmox node => ```Add Device```.

LibreNMS will be displaying the :
- CPU
- RAM
- Disks
- Network traffic
- SNMP graphs
