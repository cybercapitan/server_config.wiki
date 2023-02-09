Here's a bash script that sets up a firewall using ufw, allowing incoming and outgoing traffic only for a port read from an external .env file located at $HOME/server_config/, with error handling for the .env file and a check to ensure that the port is a valid number:
```
#!/bin/bash

# Set the path to the .env file
ENV_FILE="$HOME/server_config/.env"

# Check if the .env file exists
if [ ! -f "$ENV_FILE" ]; then
  echo "Error: The .env file was not found at $ENV_FILE"
  exit 1
fi

# Read the port from the .env file
PORT=$(grep "PORT=" "$ENV_FILE" | cut -d "=" -f 2)

# Check if the port was read successfully
if [ -z "$PORT" ]; then
  echo "Error: The port was not found in the .env file"
  exit 1
fi
```

# Regular Expression
```
# Check if the port is a valid number
if ! [[ "$PORT" =~ ^[0-9]+$ ]]; then
  echo "Error: The port must be a number"
  exit 1
fi
```
The expression "$PORT" =~ ^[0-9]+$ is a regular expression that checks if the string stored in the variable PORT is a valid number.

    * "$PORT" is the string that we want to check. The double quotes around the variable ensure that it is properly expanded, even if it contains spaces or other special characters.
    * =~ is the bash operator that performs a regular expression match. It returns true if the string on the left side matches the pattern on the right side, and false otherwise.
    * ^ is a special character that matches the beginning of a line. In this case, it ensures that the string starts with a digit.
    * [0-9] is a character class that matches any digit (0 through 9).
    * + is a quantifier that matches one or more of the preceding character or group. In this case, it ensures that the string contains at least one digit.
    * $ is another special character that matches the end of a line. In this case, it ensures that the string ends with a digit.

So, the expression "$PORT" =~ ^[0-9]+$ returns true if PORT contains a sequence of one or more digits, and false otherwise. In the script, this expression is used to check if the port read from the .env file is a valid number, and exit with an error message if it is not.

```
# Enable the firewall
ufw enable

# Set default policy to deny incoming and allow outgoing
ufw default deny incoming
ufw default allow outgoing

# Allow incoming and outgoing traffic for the specified port
ufw allow "$PORT"/tcp

# Check the status of the firewall
ufw status

```