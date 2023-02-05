## Help/ Manual
```
show_help() {
  echo "Usage: $0 [-u username] [-p password] [-g groupname]"
  echo ""
  echo "Options:"
  echo "  -u username   Specify the username for the new user. Required if not set in .env file."
  echo "  -p password   Specify the password for the new user. Required if not set in .env file."
  echo "  -g groupname  Specify the groupname for the new user. Read from .env file if not set."
  echo ""
  echo "The username, password, and groupname can also be set in a .env file in the server_configuration directory."
  echo "The format of the .env file should be as follows:"
  echo ""
  echo "  USERNAME=my_username"
  echo "  PASSWORD=my_password"
  echo "  GROUPNAME=my_groupname"
}
```
> In this version of the script, a function show_help has been added to display a help menu with a description of all possible arguments. The help menu is displayed when the --help option is provided as the first argument to the script. The script also includes a check to display the help menu and exit the script if the --help option is provided.

## Arguments, .env-file, assignments
```
# Check if the script was executed with -u and -p options
if [ "$1" == "-u" ] && [ "$3" == "-p" ]; then
  # Shift the arguments to the left and get the username and password
  username="$2"
  password="$4"
  groupname="$6"
else
  # Check if the help option was provided
  if [ "$1" == "--help" ]; then
    show_help
    exit 0
  fi

  # Read the username, password, and groupname from the .env file
  env_file="$HOME/server_config/.env"
  if [ ! -f "$env_file" ]; then
    echo "Error: $env_file not found"
    exit 1
  fi
  source "$env_file"
  username="$USERNAME"
  password="$PASSWORD"
  groupname="$GROUPNAME"
fi
```
> The source "$env_file" command is used to execute the contents of a file as if they were part of the script. When the contents of the .env file are executed, it sets the values of the USERNAME and PASSWORD variables to the values defined in the file.

In this case, the .env file is used to store the username and password for the new user, and the values are read into the username and password variables in the script. The source command is used to execute the contents of the .env file, which sets the values of the USERNAME and PASSWORD variables, which are then used as the values for the username and password variables in the script.

## Username, Password
``` 
# Check if the username and password were provided
if [ -z "$username" ] || [ -z "$password" ]; then
  echo "Error: Missing username or password"
  exit 1
fi
```
> The -z option in the if statement is used to test if a string is empty. The expression [ -z "$username" ] tests if the value of the username variable is an empty string, and the expression [ -z "$password" ] tests if the value of the password variable is an empty string. If either of these tests return true, it means that the username or password was not provided as an argument, and an error message is displayed. The exit 1 statement is used to exit the script with a non-zero status to indicate an error.

## Create
```
# Create a new user with the provided username
useradd -m -s /bin/bash "$username"
```

## Password
```
# Set the provided password for the new user
echo "$username:$password" | chpasswd
```
> The chpasswd command is used to update the password for one or more users in a batch mode. The password is provided in a standard format of username:password, separated by a colon, and passed to chpasswd using a pipe (|).

In the script, echo "$username:$password" | chpasswd sets the password for the user $username to $password.

## Group
```
# Check if a groupname was provided
if [ -n "$groupname" ]; then
  # Add the new user to the provided group
  usermod -aG "$groupname" "$username"
  echo "User successfully created with password and added to the '$groupname' group"
else
  echo "User successfully created with password"
fi
```
> The -n option in an if statement checks if the string is non-empty, meaning that its length is greater than zero. In the case of if [ -n "$groupname" ]; then, the script checks if the variable groupname has a non-empty value. If it does, the commands inside the if statement will be executed, otherwise they will be skipped