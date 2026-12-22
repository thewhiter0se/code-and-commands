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
