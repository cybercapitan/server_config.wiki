# .env
```
#!/bin/bash

# Check if the .env file exists
if [ ! -f $HOME/server_config/.env ]; then
  echo "Error: The .env file does not exist."
  exit 1
fi
```
This `if statement` checks if the file `$HOME/server_config/.env` exists or not. The `! operator` negates the exit status of the `-f test`, so the `if statement` is only executed if the file does not exist. `-f` is a test operator in Unix shell that checks if the given file exists and is a regular file.
The `echo command` prints an error message to the standard output if the file does not exist.
The `exit command` terminates the script with an exit status of 1, which indicates an error condition.

So, in simple words, if the $HOME/server_config/.env file does not exist, the script will print an error message and terminate with an exit status of 1.

# source
```
# Source the .env file
source $HOME/server_config/.env

# Assign the values from the .env file to variables
port=$SSH_PORT
address_family=$SSH_ADDRESS_FAMILY
permit_root_login=$SSH_PERMIT_ROOT_LOGIN
password_authentication=$SSH_PASSWORD_AUTHENTICATION
```
The `source command` is used in Unix shell to execute the contents of a file in the current shell environment. When you run a shell script, it runs in a new shell process, separate from your current shell environment. The `source command` allows you to execute a script in the same shell process, so that any changes made to the environment within the script are visible after the script is finished executing.

In this line, `$HOME/server_config/.env` is the path to the file to be sourced. The `.env file` contains environment variables and their values, which are to be made available in the current shell environment.

So, after running the `source $HOME/server_config/.env` command, the environment variables defined in the .env file are loaded into the current shell environment and can be accessed just like any other environment variable.

# Check vars
```
# Check if any of the variables is empty
if [ -z "$port" ] || [ -z "$address_family" ] || [ -z "$permit_root_login" ] || [ -z "$password_authentication" ]; then
  echo "Error: One or more variables are empty."
  exit 1
fi
```
This `if statement` checks if any of the variables port, address_family, permit_root_login, or password_authentication are empty. `-z` is a test operator in Unix shell that checks if the given string is empty. It returns true if the string is empty and false otherwise. The `|| operator` is the logical OR operator, which returns true if any of the conditions on its left or right side is true.

In this case, the if statement checks if any of the variables is empty (i.e., its value is an empty string), and if any of the variables is empty, the `echo command` prints an error message to the standard output, and the `exit command` terminates the script with an exit status of 1, which indicates an error condition.

So, in simple words, if any of the variables port, address_family, permit_root_login, or password_authentication is an empty string, the script will print an error message and terminate with an exit status of 1.

# Search and Replace
```
# Modify the ssh config file
sudo sed -i "s/^Port.*/Port $port/g" /etc/ssh/sshd_config
sudo sed -i "s/^AddressFamily.*/AddressFamily $address_family/g" /etc/ssh/sshd_config
sudo sed -i "s/^PermitRootLogin.*/PermitRootLogin $permit_root_login/g" /etc/ssh/sshd_config
sudo sed -i "s/^PasswordAuthentication.*/PasswordAuthentication $password_authentication/g" /etc/ssh/sshd_config
```
These four `sudo sed commands` modify the `/etc/ssh/sshd_config` file, which is the configuration file for the OpenSSH server. `sed` is a stream editor in Unix-like systems, used to perform basic text transformations on an input stream (a file or input from a pipeline). The `-i option` allows `sed` to edit the file in-place, replacing the original file with the modified version.

Each `sed command` performs the following transformation on the `/etc/ssh/sshd_config` file:

    1. It searches for a line starting with Port, AddressFamily, PermitRootLogin, or PasswordAuthentication, respectively.

    2. It replaces the entire line with a new line with the same key (i.e., Port, AddressFamily, PermitRootLogin, or PasswordAuthentication) and the value from the corresponding variable ($port, $address_family, $permit_root_login, or $password_authentication, respectively).

The `g` at the end of each `sed command` is a flag that specifies to perform the substitution globally, i.e., for all occurrences of the pattern in each line of the input.

The `sudo command` is used to run the sed `command`  with superuser privileges, since the `/etc/ssh/sshd_config` file is owned by the root user and requires elevated privileges to modify.

So, these four `sudo sed commands` modify the `/etc/ssh/sshd_config` file by replacing the values of the Port, AddressFamily, PermitRootLogin, and PasswordAuthentication keys with the values of the corresponding variables $port, $address_family, $permit_root_login, and $password_authentication, respectively.

# Systemctl
```
# Restart the ssh service to apply changes
sudo systemctl restart ssh

echo "The ssh config has been updated successfully!"
```
This `sudo systemctl restart ssh command` restarts the OpenSSH server, which is responsible for providing secure shell (SSH) services to remote users. `sudo` is used to run the command with superuser privileges, since restarting the OpenSSH server typically requires elevated privileges. `systemctl` is a command-line utility in Linux that manages system services and their configurations. systemctl provides a uniform interface to manage various system services, including SSH. The restart argument instructs systemctl to restart the specified service (in this case, the ssh service).

So, this `sudo systemctl restart ssh` command restarts the OpenSSH server, allowing any changes made to the /etc/ssh/sshd_config file to take effect.