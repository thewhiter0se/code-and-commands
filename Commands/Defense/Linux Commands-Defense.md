## Endpoint inventory and monitoring  
```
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
```
## Identities and permissions  
```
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
```
## Logs and auditing
```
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
```
## Hardening and configuration review  
```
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
## File integrity and metadata  
```
file sample.bin  
stat sample.bin  
sha256sum sample.bin  
sha512sum sample.bin  
sha256sum -c checksums.txt  
b2sum sample.bin  
```
## Binary and file inspection (install tools if missing)  
```
xxd -l 128 sample.bin  
hexdump -C -n 128 sample.bin  
strings -n 8 sample.bin | head -50  
exiftool sample.jpg  
readelf -h sample.elf  
readelf -S sample.elf  
objdump -f sample.elf  
objdump -h sample.elf  
yara --version  
yara local-rules.yar sample.bin  
clamscan sample.bin  
```
## Offline packet analysis  
```
tcpdump -D  
tcpdump -nn -r lab.pcap  
tshark -r lab.pcap  
tshark -r lab.pcap -Y dns  
tshark -r lab.pcap -Y tls  
tshark -r lab.pcap -Y tcp  
tshark -r lab.pcap -Y icmp  
tshark -r lab.pcap -q -z io,phs  
tshark -r lab.pcap -q -z conv,tcp  
capinfos lab.pcap  
zeek -r lab.pcap  
suricata -r lab.pcap -l ./lab-alerts  
```
## Script review
```
shellcheck ./script.sh
```
