# Objective

In this lab, the goal was to set up the fw01 VM as well as the wks01 VM, by assigning IP addresses and ensuring connectivity. I used Pfsense and the Windows OS and Powershell to do so.

# Vocab & Important Terms

* The lab mentioned a default gateway a couple times. The default gateway is the traffic director within a network. It connects different parts, allowing machines to communicate with each other. Think of it as the bridge between your local network and the wider internet. 
* DNS I was also unfamiliar with but is is like the internet phonebook. Translates friendly domain names like google.com to an ip address 192.168.40.39
* PFsense is basically a big toolkit that's free and open-source it is a firewall and router and can handle multi-WAN connections.
* firewalls: provide routing between a network and upstream gateway. ex. protection/rules
* upstream gateway: refers to the direction of network traffic, in terms of where requests get forwarded to to connect to another network segment
* GUI: graphical user interface (subset of UI)
* PPP: point-to-point protocol, a DL layer communication protocol for 2 routers

# Setting up a firewall:

2 network interfaces: 1 to WAN (upstream) and 1 to LAN
using PfSense: assign correct interfaces to WAN and Lan (em0 and em1) in "Assign Interfaces" section
cross-reference MAC addresses for assurance
set interface IP addresses (default gateway for WAN and LAN address for LAN)

# Troubleshooting

No troubleshooting for this lab