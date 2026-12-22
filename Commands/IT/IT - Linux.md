## Files, text, and navigation
```
pwd
ls -lah
cd .
tree -L 2
mkdir -p lab
touch lab/notes.txt
cp lab/notes.txt lab/copy.txt
cat lab/notes.txt
less lab/notes.txt
head -n 20 lab/notes.txt
tail -n 20 lab/notes.txt
wc -l lab/notes.txt
grep -in 'error' lab/notes.txt
find ./lab -type f
sort lab/notes.txt
sort lab/notes.txt | uniq -c
cut -d ',' -f 1 lab/notes.txt
awk '{print $1}' lab/notes.txt
sed -n '1,20p' lab/notes.txt
diff -u lab/notes.txt lab/copy.txt
which python
command -v python
type cd
history
man grep
```
## Archives and file permissions
```
tar -czf lab.tar.gz lab/
tar -tzf lab.tar.gz
unzip -l lab.zip
chmod 600 lab/notes.txt
chmod 644 lab/copy.txt
umask
du -sh lab/
```
Read = 4, Write = 2, Execute = 1
## IP and network troubleshooting
```
ip addr
ip -br addr
ip link
ip route
ip -6 route
ip neigh
ss -tuln
ss -tn
ping -c 4 127.0.0.1
ping -6 -c 4 ::1
tracepath 127.0.0.1
traceroute 127.0.0.1
ip route get 127.0.0.1
resolvectl status
dig example.com
nslookup example.com
hostname -I
```
## Linux help
```
man ip
man ss
man tcpdump
man openssl
nmap --help
curl --help
```
## User accounts and groups
```
whoami                           # Show the current username
id                               # Show current user and group IDs
id labuser                       # Show a user's UID and groups
getent passwd labuser            # Look up a user's account record
getent group labgroup            # Look up a group
sudo useradd -m labuser           # Create a user with a home directory
sudo passwd labuser               # Set or reset a password interactively
passwd                           # Change your own password
sudo passwd -S labuser            # Show password status and aging fields
sudo passwd -e labuser            # Expire password; require a change at next login
sudo groupadd labgroup            # Create a standard group
sudo usermod -aG labgroup labuser # Append membership to the group
sudo gpasswd -d labuser labgroup  # Remove membership from the group
sudo passwd -l labuser            # Lock password authentication for an account
sudo passwd -u labuser            # Unlock password authentication if permitted
sudo userdel labuser              # Remove the disposable account; retain home files
```
## Password aging
```
sudo chage -l labuser             # Display password-aging information
sudo chage -m 1 labuser           # Minimum days between password changes
sudo chage -M 90 labuser          # Maximum password age in days
sudo chage -W 14 labuser          # Warn 14 days before expiration
sudo chage -I 7 labuser           # Disable login after 7 days of expired password
sudo chage -d 0 labuser           # Require password change at next login
```
