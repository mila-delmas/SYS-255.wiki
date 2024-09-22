# Objective

In this lab, our goal was to configure DHCP (RockyOS) on our network and to successfully connect remotely via SSH.

# Vocab

* SSH - secure log-in to remote machines
* Wheel - Linux term for an admin account

# Configautions
use nmtui 

IP Address and Netmask 
10.0.5.3/24
Gateway
10.0.5.2
DNS
10.0.5.5
Search Domain
mila.local
Hostname
dhcp01-mila

# Troubleshooting

I was unable to ping dhcp from wks but I then realized that I hadn't properly created pointers in DNS. (took longer than I liked to figure that out)
