how to allow or deny access to SSH for a user on Rocky Linux

vi /etc/ssh/sshd_config
PermitRootLogin no

try to log into toor via PowerShell to test

then use journalctl -u sshd --no-pager | grep "root" because cat didn't work as the file secure didn't exist