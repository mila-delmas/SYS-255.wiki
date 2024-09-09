# Objective
In this lab, the goal is to set up an Active Directory and DNS for a 10.0.5.0/24 network using Server Manager. I added Active Directory Domain Services, created domain and user accounts, and set up DNS records for the firewall. After connecting my workstation to the domain, I logged in with the new account and tested the DNS settings.

# Vocab:

* ADDS: Active Directory Domain Services, a platform for managing users, computers, and other admin management
* DOMAIN admin: have credentials in the Active Directory, have power over everything in an AD domain
* LOCAL admin: have credentials stored locally in Windows OS, have power over everything in a single OS
* domain controller: server in charge of managing a Windows domain, such as network and identity security (authentication & verification)
* forest: an encapsulation of domains that do not share certain commonalities
* forward lookup zone: maps domain names to ip addresses
* reverse lookup zone: maps ip addresses to domain names
* aaaa record: ipv6 address record- links domain names to ipv6 addresses
* ptr record: DNS pointer record, provides a domain name associated with an ip address

# Server Manager/Adding ADDS

* manage> add roles and features > active directory domain services > restart destination server
* ADDS Configuration wizard > Add a new forest

**_Important: DOMAIN admins with credentials in Active Directory have control over the entire AD domain, while LOCAL admins with credentials stored on a specific Windows OS have control over that individual operating system._**

# Server Manager/Adding a DNS Record

* Server Manager > Tools > DNS
* find mila.delmas under Admin server > Forward Lookup zones
* New host (A or AAAA) > add-in name (ad01-mila & fw01-mila) and IP address > Create associated PTR record
* Reverse Lookup Zone > New Zone > 10.0.5.x & 10.0.5.2

# Update PTR Records

* back in mila.delmas, folder under Forward Lookup Zones uncheck and apply "Create associated PTR record", then re-check it and apply (for all)
* Refresh the created Reverse Lookup zone and make sure they are successful

# WKS-01 Setup

* change DNS to ad01s address: 10.0.5.5
* ping fw01-mila
* nslookup 10.0.5.2 (should show ad01... & fw01... and its addresses)
* ping a few more items to double-check the connection
_* in the same place that the WS name is changed, change the WS domain to "mila" in order to be prompted for an admin pw to add the computer to the domain _

# Troubleshooting

The last step in the WKS-01 setup did not work as I ran into an error that mila was not found. Now I also know and realized in the lab that I at some point messed up and typed mila.delmas as my domain name and not mila.local. I am able to work around that when needed but now I think that is the cause for my issue here as I am on the last step.