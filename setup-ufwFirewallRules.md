Here's a bash script that sets up a `firewall` using `ufw`, allowing incoming and outgoing traffic only for a port read from an external `.env` file located at `$HOME/server_config/`, with error handling for the .env file and a check to ensure that the port is a valid number:

# .env
```
#!/bin/bash

# Set the path to the .env file
ENV_FILE="$HOME/server_config/.env"

# Check if the .env file exists
if [ ! -f "$ENV_FILE" ]; then
  echo "Error: The .env file was not found at $ENV_FILE"
  exit 1
fi
```
The code block `if [ ! -f "$ENV_FILE" ]; then ... fi` performs a check to see if the file specified by the variable `ENV_FILE` exists.

    > `[ ! -f "$ENV_FILE" ]` is a test command that returns true if the file `"$ENV_FILE"` does not exist (the `!` negates the test), and false otherwise.
    > `if [ ! -f "$ENV_FILE" ]; then` starts the conditional block that is executed if the test returns true.
    > `echo "Error: The .env file was not found at $ENV_FILE"` outputs an error message to the terminal, indicating that the .env file was not found.
    > `exit 1` terminates the script with a status code of 1, indicating that an error occurred.

So, this code block checks if the .env file exists, and exits the script with an error message if it does not. The check is performed to ensure that the script has the necessary information to set up the firewall correctly.

# Port
```
# Read the port from the .env file
PORT=$(grep "PORT=" "$ENV_FILE" | cut -d "=" -f 2)
```
The line PORT=$(grep "PORT=" "$ENV_FILE" | cut -d "=" -f 2) sets the value of the variable PORT based on the contents of the file specified by the variable ENV_FILE.

    > `grep "PORT=" "$ENV_FILE"` searches the file `"$ENV_FILE"` for the string "PORT=". The `grep` command returns all lines that contain the specified pattern.
    > `cut -d "=" -f 2` extracts the second field (delimited by `=`) from the output of `grep`. The `cut` command is used to extract a specific portion of the data.
    > `$(...)` is a command substitution syntax that captures the output of the command inside the parentheses and assigns it to the variable `PORT`.

So, the line `PORT=$(grep "PORT=" "$ENV_FILE" | cut -d "=" -f 2)` sets the value of `PORT` to the value specified in the `.env` file, after the `grep` and `cut` commands extract it from the file. The `PORT` value is used later in the script to set up the firewall rules.

# Check Var
```
# Check if the port was read successfully
if [ -z "$PORT" ]; then
  echo "Error: The port was not found in the .env file"
  exit 1
fi
```
The code block if [ -z "$PORT" ]; then ... fi checks if the value of the variable PORT is empty.

    > `[ -z "$PORT" ]` is a test command that returns true if the value of `PORT` is an empty string, and false otherwise.
    > `if [ -z "$PORT" ]; then` starts the conditional block that is executed if the test returns true.
    > `echo "Error: The port was not found in the .env file"` outputs an error message to the terminal, indicating that the value for the `PORT` was not found in the .env file.
    > `exit 1` terminates the script with a status code of 1, indicating that an error occurred.

So, this code block checks if the value of `PORT` was successfully extracted from the `.env` file and is not empty. If the value is empty, the script outputs an error message and exits with a status code of 1.

# Regular Expression
```
# Check if the port is a valid number
if ! [[ "$PORT" =~ ^[0-9]+$ ]]; then
  echo "Error: The port must be a number"
  exit 1
fi
```
The expression `"$PORT" =~ ^[0-9]+$` is a regular expression that checks if the string stored in the variable PORT is a valid number.

    > `"$PORT"` is the string that we want to check. The double quotes around the variable ensure that it is properly expanded, even if it contains spaces or other special characters.
    > `=~` is the bash operator that performs a regular expression match. It returns true if the string on the left side matches the pattern on the right side, and false otherwise.
    > `^` is a special character that matches the beginning of a line. In this case, it ensures that the string starts with a digit.
    > `[0-9]` is a character class that matches any digit (0 through 9).
    > `+` is a quantifier that matches one or more of the preceding character or group. In this case, it ensures that the string contains at least one digit.
    > `$` is another special character that matches the end of a line. In this case, it ensures that the string ends with a digit.

So, the expression `"$PORT" =~ ^[0-9]+$` returns true if PORT contains a sequence of one or more digits, and false otherwise. In the script, this expression is used to check if the port read from the .env file is a valid number, and exit with an error message if it is not.

```
# Enable the firewall
ufw --force enable
```
You can bypass the prompt by using the `--force` option with the ufw command.


# ufw default
```
# Set default policy to deny incoming and allow outgoing
ufw default deny incoming
ufw default allow outgoing
```
The two commands `ufw default deny incoming` and `ufw default allow outgoing` set the default policy for the firewall rules in Ubuntu's Uncomplicated Firewall (ufw).

    > `ufw default deny incoming` sets the default policy to deny all incoming traffic. This means that all incoming connections to the system are blocked by default, unless a specific rule is added to allow them.
    > `ufw default allow outgoing` sets the default policy to allow all outgoing traffic. This means that all outgoing connections from the system are allowed by default, unless a specific rule is added to block them.

Together, these two commands set up a basic firewall configuration that blocks all incoming connections and allows all outgoing connections. Additional rules can be added to allow incoming traffic for specific services or ports.

```
# Allow incoming and outgoing traffic for the specified port
ufw allow "$PORT"/tcp

# Check the status of the firewall
ufw status

```