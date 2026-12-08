# PostgreSQL Installation

## Steps to install PostgreSQL and all its dependencies

### 1. Update and Upgrade system:
```
sudo apt update && sudo apt -y full-upgrade
```
This command performs a full system upgrade. It installs the latest versions of all packages on the system, including kernel updates and other system components. 

The `-y` option automatically answers "Yes" to any prompts during the upgrade.

### 2. Check if a Reboot is required (Optional):
```
[ -f /var/run/reboot-required ] && sudo reboot -f
```
The purpose of this command is to automatically reboot the system if a package or system update has been applied that requires a reboot to take effect. 

The existence of the `/var/run/reboot-required` file is often an indicator that such updates have been installed.

### 3. Check the Package Policy and Available Versions of PostgreSQL (Optional):

```
apt policy postgresql
```
This command will display information about the PostgreSQL package, including the installed version (if any) and the available versions in your configured repositories.

### 4. Download the PostgreSQL GPG public key:

This command downloads the `PostgreSQL GPG public key` and adds it to the system's trusted keyring, allowing the system to verify the authenticity of packages and repositories related to PostgreSQL during package management operations

```
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg
```

The command performs the following actions:

* `curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc`: This part of the command uses curl to download the PostgreSQL GPG (GNU Privacy Guard) public key from the specified URL. The *-fsSL* options are used to perform a silent, fail-safe, and follow-redirects download of the key.

* `|`: This is a pipe operator, which passes the output of the curl command as input to the next command.

* `sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg`: This part of the command uses gpg to dearmor the downloaded key (convert it to binary format) and then save it as `/etc/apt/trusted.gpg.d/postgresql.gpg`. This is typically done to add the PostgreSQL public key to the system's list of trusted keys, which is used for verifying the authenticity of packages and repositories signed by PostgreSQL.

### 5. Make PostgreSQL packages available for installation and updates:
```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
```
This command effectively adds a new file (pgdg.list) inside the `/etc/apt/sources.list.d/ `directory with the PostgreSQL repository configuration, making PostgreSQL packages available for installation and updates using the APT package manager on the system.

### 6. Install PostgreSQL:
```
sudo apt install postgresql-14
```
This command is used to install PostgreSQL version 14 on a Debian-based Linux system like Ubuntu:

*Note: To install a specific version of PostgreSQL, you can use the `postgresql-[version]` package naming convention, where [version] represents the desired PostgreSQL version number. If you want to install a different version of PostgreSQL, simply replace [version] with the version you want.*

### 7. Check if PostgreSQL is installed properly:

Finally to check if PostgreSQL is installed properly :  

#### 1. Check PostgreSQL Version:
```css
postgres --version
```
#### 2. Check PostgreSQL Service Status:
```lua
systemctl status postgresql@14-main.service
```
#### 3. Connect to PostgreSQL:
```
sudo -u postgres psql
```
Try connecting to the PostgreSQL database server using the `psql` command. This will verify that you can interact with the PostgreSQL database.

---

# PostgreSQL Configuration

## Changes in the PostgreSQL Configuration (`postgresql.conf`) file.

To access and edit the PostgreSQL configuration file, navigate to the following location: `/etc/postgresql/14/main/`.

```bash
cd /etc/postgresql/14/main/
```

Remember that making changes to configuration files like `postgresql.conf` require superuser privileges, so you need to use `sudo` to edit the file:

```
sudo nano postgresql.conf
```
In the `Connection Settings` section of the postgresql.conf file, the configuration for the listen_addresses parameter is specified.

Here's an example of how the default configuration will look like:

```bash
# - Connection Settings -

# listen_addresses = 'localhost'		# what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
```
The listen_addresses parameter in PostgreSQL's `postgresql.conf` file controls which IP addresses or hostnames the PostgreSQL server listens on for incoming connections.

Change the following configuration to:

```bash
# - Connection Settings -

listen_addresses = '*'	# what IP address(es) to listen on;
                        # comma-separated list of addresses;
                        # defaults to 'localhost'; use '*' for all
                        # (change requires restart)
```
`The asterisk (*)`: It is used as a wildcard to indicate that PostgreSQL should listen on all available network interfaces and IP addresses. Here, PostgreSQL will accept incoming connections from any IP address, including those from the local machine and remote hosts that can reach the PostgreSQL server's network interfaces.

NOTE: Any changes made to the configuration files will require a restart of the `PostgreSQL service` for the new configuration to take effect.

```
sudo systemctl restart postgresql
```
## Changes in the PostgreSQL Host-Based Authentication (`pg_hba.conf`) file.

To access and edit the PostgreSQL configuration file, navigate to the following location: `/etc/postgresql/14/main/`

```bash
cd /etc/postgresql/14/main/
```

Remember that making changes to configuration files like `pg_hba.conf` require superuser privileges, so you need to use `sudo` to edit the file:

```
sudo nano pg_hba.conf
```
Here's an example of how the default configuration will look like:
```bash
# PostgreSQL Client Authentication Configuration File
# ===================================================
```
Add the additional line in the configuration as follows: 

```bash
# PostgreSQL Client Authentication Configuration File
# ===================================================
host all all 0.0.0.0/0 trust
```
The rule allows unrestricted, trust-based access to all databases for all users from any IP address (0.0.0.0/0).

Here's what each part of this rule means:

* `host`: Specifies that this is a host-based authentication rule.

* `all`: Specifies that the rule applies to all PostgreSQL databases.

* `all`: Specifies that the rule applies to all PostgreSQL database users.

* `0.0.0.0/0`: Specifies the IP address range that this rule applies to. In this case, 0.0.0.0/0 means that it applies to any IP address, essentially allowing connections from any source.

* `trust`: This is the authentication method, and it means that PostgreSQL will trust any incoming connection without requiring a password or any further authentication.

*NOTE: . `trust` should only be used in situations where you have other security measures in place, such as network-level firewalls or other access controls, to restrict who can reach your PostgreSQL server.*

*To enhance the security of the PostgreSQL database, a more secure rule typically involves using password-based or certificate-based authentication.*

### Rules that use different authentication methods:

### 1. Password Authentication (md5):

* Password authentication is a common method used to secure connections to a PostgreSQL database by requiring users to provide a valid username and password combination for authentication.

* When a client attempts to connect, the PostgreSQL server requests the client to send a password.

* The client computes an MD5 hash of the password and sends it to the server.

```css
host all all 0.0.0.0/0 md5
```
### 2. Peer Authentication:

* Peer authentication is a method used for local connections to a PostgreSQL database where the operating system's user name is used as the PostgreSQL username. 

* No password is required for authentication.

* When a client connects to the database server from the local machine, the server checks if the client's operating system user name matches an existing PostgreSQL role.

```css
local all all peer
```

### 3. Certificate Authentication:

* Certificate authentication is a method used to secure connections to a PostgreSQL database by requiring clients to provide a valid SSL/TLS certificate to authenticate themselves.

* When a client attempts to connect, the PostgreSQL server requests the client to provide a valid SSL/TLS certificate.

* The client presents its certificate, and the server validates the certificate's authenticity and checks whether it's signed by a trusted certificate authority (CA).

* If the certificate is valid and trusted, the user is authenticated, and the connection is allowed. 

* No password is required.

```css
hostssl all all 0.0.0.0/0 cert
```

### 4. Reject Access:

* This rule explicitly denies access from all sources.
* It can be used to block all connections if necessary.
```css
host all all 0.0.0.0/0 reject
```

NOTE: Any changes made to the configuration files will require a restart of the `PostgreSQL service` for the new configuration to take effect.

```
sudo systemctl restart postgresql
```

### The Command To Executes PostgreSQL's psql Scripts: 

```
sudo -u postgres psql -d [database] -a -f [/path/to/script.sql]
``` 
Here's a breakdown of the command:

* `sudo -u postgres`: This part of the command switches to the postgres user, which is a superuser often used to manage PostgreSQL.

* `psql`: This is the PostgreSQL command-line tool used to interact with the PostgreSQL database.

* `-d pts_dev`: This option specifies the target database, in this case, *pts_dev*. It means that the SQL commands in the script will be executed in the *pts_dev* database.

* `-a`: This option tells psql to echo all SQL commands to the standard output.

* `-f /path/to/script.sql`: This specifies the file containing the SQL commands you want to execute. 

---

# Manage the PostgreSQL service

### Here are some common tasks for managing the PostgreSQL service:

### 1. Start PostgreSQL:

To start the PostgreSQL service, use the following command:

```bash
sudo systemctl start postgresql
```

### 2. Stop PostgreSQL:

To stop the PostgreSQL service, use the following command:

```bash
sudo systemctl stop postgresql
```

### 3. Restart PostgreSQL:

To restart the PostgreSQL service, use the following command:

```bash
sudo systemctl restart postgresql
```

### 4. Enable PostgreSQL to Start on Boot:

To configure PostgreSQL to start automatically when the system boots, use the following command:

```bash
sudo systemctl enable postgresql
```

### 5. Disable Automatic Startup:

To prevent PostgreSQL from starting automatically when the system boots, use the following command:

```bash
sudo systemctl disable postgresql
```

### 6. Check the Status of PostgreSQL:

To check the current status of the PostgreSQL service, use the following command:

```bash
sudo systemctl status postgresql
```

### 7. Reload Configuration:

If changes are made to PostgreSQL's configuration files (e.g., `postgresql.conf` or `pg_hba.conf`), to apply those changes without restarting the service by using:

```bash
sudo systemctl reload postgresql
```

### 8. View PostgreSQL Logs:

To view PostgreSQL's logs, use `journalctl` or access the log files in the PostgreSQL data directory, located in `/var/log/postgresql/`.

```bash
journalctl -u postgresql
```

These commands manage and monitor the PostgreSQL service on a systemd-based system.
