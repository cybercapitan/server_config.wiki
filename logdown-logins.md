# Overview

This script is written in the Bash shell language and it modifies the sshd_config file located at /etc/ssh/sshd_config.

Here's what the script does:

    1. Define the new values for the parameters port, address_family, permit_root_login, and password_authentication.

    2. Backup the original sshd_config file by copying it to /etc/ssh/sshd_config.bak.

    3. Use the sed command to replace the values in the sshd_config file. The -i option is used to make the changes in-place, and the s command is used to perform a search and replace operation. The g option at the end of each sed command means "global", which means that all occurrences of the pattern will be replaced.

    4.Restart the SSH service by using the systemctl restart ssh command to apply the changes made to the sshd_config file.

This script sets the Port to 2222, AddressFamily to inet, PermitRootLogin to no, and PasswordAuthentication to no. The script is useful for configuring the SSH service in a more secure way.

```
#!/bin/bash
# Define the new values for the parameters
port=2222
address_family=inet
permit_root_login=no
password_authentication=no

# Backup the original file
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

# sed
```
# Replace the values in the file
sed -i "s/#\?Port.*/Port $port/g" /etc/ssh/sshd_config
sed -i "s/#\?AddressFamily.*/AddressFamily $address_family/g" /etc/ssh/sshd_config
sed -i "s/#\?PermitRootLogin.*/PermitRootLogin $permit_root_login/g" /etc/ssh/sshd_config
sed -i "s/#\?PasswordAuthentication.*/PasswordAuthentication $password_authentication/g" /etc/ssh/sshd_config
```
The `sed` lines perform a search-and-replace operation on the sshd_config file located at /etc/ssh/sshd_config.

Here's what the line for e.g. `Port` does:

    1. The -i option specifies that the changes should be made in-place, that is, directly to the file itself, rather than to a copy of the file.

    2. The s command specifies that a search-and-replace operation will be performed.

    3. The first argument to the s command is the pattern to search for. The pattern is a regular expression, and it matches any line that starts with # or Port, followed by any number of characters (represented by .*). The # is preceded by \? which means that it matches zero or one # character. This allows the line to match either commented-out (preceded by a #) or uncommented (not preceded by a #) lines.

    4. The second argument to the s command is the replacement text. In this case, it is Port $port, where $port is a variable that holds the value 2222. The replacement text will be written to the file in place of any line that matches the pattern.

    5. The g at the end of the s command specifies that the replacement should be performed globally, that is, for all occurrences of the pattern in the file.

In short, this line searches for any line that starts with # or Port in the sshd_config file and replaces it with Port $port, where $port is 2222.

# Systemctl
```
# Restart the ssh service to apply changes
systemctl restart ssh
```
The systemctl restart ssh command is used at the end of the script to apply the changes made to the sshd_config file. The changes made to the file only become effective after the SSH service is restarted.

The systemctl command is used to control the system manager and it is the preferred method of managing services on systems using the Systemd init system. The restart option is used to restart the SSH service, and the ssh argument specifies which service to restart.

After the SSH service is restarted, the new configurations in the sshd_config file will be applied and will be in effect until the next time the service is restarted or the machine is rebooted. This is why it's important to restart the SSH service after modifying the sshd_config file.