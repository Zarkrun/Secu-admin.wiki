# 0. Network Diagram 

Here is a network diagram of our current infrastructure.
<img width="1452" alt="image" src="https://github.com/user-attachments/assets/4191bba0-80d6-40bb-b7df-a4f2f5f120d9" />


# 1. Setting up Proxmox And Pfsense
### 1.1 Connection to Proxmox
Our proxmox website can be accessed with the url : _https://hyp-01.lab.ephec-ti.be_

After login in here is the interface we're introduce to :

<img width="2880" alt="image" src="https://github.com/user-attachments/assets/3c37f80a-eb04-4399-a612-2c16a1681c49" />


En premier lieu on a changé le mot de passe :

<img width="240" alt="image" src="https://github.com/user-attachments/assets/349cd0bb-1cae-4353-9a4e-552e508d333b" />

# 1.2. launching and configuring the PFsense VM

On lance la vm PFsense (fwns1301) depuis Proxmox et on rentre dans la console pour commencer les configurations :

- On le configure avec une interface **STATIQUE**, **sans VLAN Tagging**, une ip **172.31.90.13/24**, une default gateway et un dhcp server **172.31.90.254**


<img width="723" alt="image" src="https://github.com/user-attachments/assets/6169e048-2b70-428a-bd1e-edc4a3e3a9b0" />


- On assigne le nom des interfaces, vtnet0 => WAN et vtnet1 => LAN

<img width="1310" alt="image" src="https://github.com/user-attachments/assets/99e863ad-8ec6-4df6-bd18-96c2d71ffe9b" />

- On donne l'ip aux interfaces LAN et WAN

Wan: **172.31.90.13/24**

<img width="723" alt="image" src="https://github.com/user-attachments/assets/7df9832f-f7d6-414b-a1d0-3e830f7e18a3" />

Lan: **172.31.80.213/24**

<img width="723" alt="image" src="https://github.com/user-attachments/assets/a14b884d-37a1-4680-bcb1-b9b667696354" />

# 1.3. Connecting to the Ephec jump server

On se connecte a distance au jump server => **193.190.65.82:33893**

<img width="805" alt="image" src="https://github.com/user-attachments/assets/ae0b876f-8726-4866-a13b-aedae8562d29" />

Puis on rentre notre login

<img width="2272" alt="image" src="https://github.com/user-attachments/assets/669e94f4-e983-431b-84ed-241f58dadf44" />

## 2. Configuration du firewall PFsense

On se connecte au serveur web psfense avec l'ip 172.31.80.213 qu'on avait défini pendant la configuration

<img width="1665" alt="image" src="https://github.com/user-attachments/assets/66ebea06-a26c-42a8-aae4-38bc1cf94f40" />

Dans Interfaces > Assignments > VLANs : on crée d'une nouvelle vlan 130 qu'on attache au VMNet(OPT1)

<img width="2320" alt="image" src="https://github.com/user-attachments/assets/8a315fb1-b84c-420f-ac96-56f3ec11936a" />

After this we go back Interfaces > Assignments and we add the new interface

<img width="2268" alt="image" src="https://github.com/user-attachments/assets/594432d9-2f77-4e8c-afc9-6ab128417538" />

-On l'active et on lui donne une ip statique 10.13.0.2

<img width="1193" alt="image" src="https://github.com/user-attachments/assets/7904368c-9a39-4e45-a728-5cbd96d6e4fc" />

-On lui donne rule any/any

<img width="2277" alt="image" src="https://github.com/user-attachments/assets/2a40792c-60c9-4fdb-832c-c32a51b92c0b" />

<img width="1600" alt="image" src="https://github.com/user-attachments/assets/c2dc4cb8-2c8f-4711-a3b9-648b054a91f5" />

-Setup DHCP KHEA ps : ( Il faut vérifier si le dhcp pool est bon ) 

<img width="1584" alt="image" src="https://github.com/user-attachments/assets/93355646-a133-4e27-a198-c0ded2706b76" />

#Test

Depuis la console pfsense, on rentre dans le ?shell? et on essaie de ping internet

ping google

<img width="1852" alt="image" src="https://github.com/user-attachments/assets/37305640-5dae-4736-b339-554550b7706f" />

<img width="1840" alt="image" src="https://github.com/user-attachments/assets/7b028fac-0464-4a95-a1b5-8d70bb8e0693" />

Installaer VM1013

<img width="2674" alt="image" src="https://github.com/user-attachments/assets/c4eea0bf-9d5a-4768-91d9-94a5e8fac7f5" />

<img width="2684" alt="image" src="https://github.com/user-attachments/assets/a6183369-acf7-4974-b854-2dd11ddbcf5f" />

<img width="2316" alt="image" src="https://github.com/user-attachments/assets/fef232ce-ae90-4a3f-b1b2-f3056ad25cd1" />

<img width="2343" alt="image" src="https://github.com/user-attachments/assets/0ca31df4-a886-485d-a1b1-136041432ba4" />























