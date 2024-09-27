# Objective 

In this lab, the goal was to configure a DHCP server on my network and test it by setting up DHCP on my workstation and then analyzing the traffic with Wireshark.

# Vocab
DHCP Release: A message from the client requesting the DHCP server to release the assigned IP.
DHCP Discover: A broadcast message from a client to locate the DHCP server.
DHCP Offer: A broadcast from the server offering an available IP address.
DHCP Request: The client’s request to the server for the offered IP, sent as a broadcast.
DHCP ACK: The server’s acknowledgment of the client’s new IP

# DHCP Configuration:

start and check dhcp services (systemctl start dhcpd, systemctl status dhcpd)
enable service to start on boot (systemctl enable httpd)
configure firewall to allow dhcp: firewall-cmd --add-service=dhcp --permanent
restart firewall (firewall-cmd --reload)

# Troubleshooting

Log Directory Issues: When troubleshooting logs, I used systemctl status dhcpd and journalctl -u sshd since /var/log/messages and /var/log/secure directories were missing.