Apache Lab

Apache Set Up
* Start(web01-[name]) after snapshot.
* Configured network settings (IP, gateway, DNS) using nmtui.
* Set the hostname to web01-[name].
* Restarted the network service to apply changes.

Local Admin User:
* Created a local user named [name].
* Set a password for [name].
* Added [name] to the wheel group for admin rights (sudo).
* Test.

DNS Configuration:
* On the domain controller (ad01-[name]), added DNS A (forward lookup) and PTR (reverse lookup) records for web01-[name].

Apache Installation & Firewall:
* Installed the Apache web server (httpd) package. 
sudo yum install httpd
* Opened ports 80 (HTTP) and 443 (HTTPS) in the server's firewall.
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=443/tcp --permanent
sudo firewall-cmd --reload
* Enabled and started the httpd service.
sudo systemctl enable/start httpd
* Verified the default Apache page was accessible via a web browser using the hostname (web01-[name]).

Custom Web Page:
* Disabled the default Apache welcome page.
(editing /etc/httpd/conf.d/welcome.conf)
* Navigated to the web root directory: cd /var/www/html
* Created a basic custom index.html file (using sudo vi index.html or sudo nano index.html)(like vi more).
* Tested viewing the new custom page in the browser (http://web01-[name]).

PHP Installation:
* Installed the PHP package using sudo yum install php -y.
* Restarted the Apache service to load PHP module: sudo systemctl restart httpd.
* Created a simple index.php file in /var/www/html/ (using sudo vi /var/www/html/index.php) to test PHP processing.
* Tested viewing the PHP page in the browser (http://web01-[name]/index.php).

Domain Join:
* Installed required packages (realmd, samba, etc.) for joining Active Directory.
sudo yum install -y realmd samba-common oddjob oddjob-mkhomedir sssd
* Joined web01-[name] to the Active Directory domain ([your domain name]) using domain admin credentials.
sudo realm join --user=[DomainAdmin]@[YOURDOMAIN.LOCAL] [YOURDOMAIN.LOCAL]
* Verified the join was successful using realm list.
* Tested logging into web01-[name] via SSH using domain credentials.