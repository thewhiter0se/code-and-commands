```
### Linux — endpoint inventory and monitoring  
  
uname -a  
cat /etc/os-release  
hostnamectl  
uptime  
free -h  
df -h  
lsblk  
ps aux  
ps -eo pid,ppid,user,comm  
top  
pstree -p  
systemctl --failed  
systemctl list-units --type=service --state=running  
systemctl list-unit-files --type=service  
systemctl list-timers --all  
systemctl status ssh  
sudo lsof -i -P -n  
sudo ss -tulpn  
ss -tan  
  
### Linux — identities and permissions  
  
whoami  
id  
groups  
getent passwd  
getent group  
getent group sudo  
who  
w  
last  
ls -la .  
stat sample.bin  
namei -l sample.bin  
getfacl sample.bin  
  
### Linux — logs and auditing
  
journalctl -b -p warning  
journalctl --since today  
journalctl -u ssh --since today  
journalctl --disk-usage  
tail -n 50 /var/log/syslog  
grep -i 'error' /var/log/syslog  
grep -i 'failed' /var/log/auth.log  
sudo dmesg --level=err,warn  
sudo auditctl -s  
sudo auditctl -l  
sudo aureport --summary  
sudo ausearch -m USER_LOGIN -ts today  
  
### Linux — hardening and configuration review  
  
sudo ufw status verbose  
sudo nft list ruleset  
sudo iptables -S  
sudo firewall-cmd --list-all  
getenforce  
sestatus  
sudo aa-status  
sudo sshd -t  
sudo sshd -T  
sysctl net.ipv4.ip_forward  
findmnt  
lsmod  
apt list --upgradable  
dnf check-update  

```
