# Docker Installation

## Steps to install docker and all its dependencies

### 1. Update system:
```
sudo apt update
```

### 2. Fetching Docker's GPG (GNU Privacy Guard):
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

This command fetches Docker's GPG (GNU Privacy Guard) key from the specified URL using and then adds it to the APT keyring using `sudo apt-key add`, allowing your system to verify the authenticity of Docker packages when you add Docker's repository to your package sources.

### 3. Adds Docker repository to your list of APT (Advanced Package Tool):
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
```

### 4. Update system:
```
sudo apt update
```

### 5. Docker CE package versions available (Optional):

The `apt-cache policy docker-ce` command is used to display the candidate Docker CE package versions available in your APT software sources and show which version would be installed if you were to install or upgrade the docker-ce package.
```
apt-cache policy docker-ce
```
Here's an example of the output :
```less
docker-ce:
  Installed: (none)
  Candidate: 5:20.10.7~3-0~ubuntu-bionic
  Version table:
     5:20.10.7~3-0~ubuntu-bionic 500
        500 https://download.docker.com/linux/ubuntu bionic/stable amd64 Packages

```

### 6. Install Docker:
```
sudo apt install docker-ce
```

The command `sudo apt install docker-ce` is used to install Docker Community Edition (CE) on a Debian-based Linux system, such as Ubuntu. It installs the latest version of Docker CE available from your configured repositories.

`docker-ce`: This is the package name for Docker Community Edition, the version of Docker designed for development and testing.

### 7. Check if Docker is installed properly:

Finally to check if docker is installed properly:  

#### 1. Check Docker Version:
```css
docker --version
```
#### 2. Verify Docker Service Status:
```lua
sudo systemctl status docker
```
#### 3. Run a Docker Command:
```
docker run hello-world
```
### 8. Add current user to the Docker group:
```bash
sudo usermod -aG docker ${USER}
```
This command is used to add the current user to the `docker` group on a Linux system. This step is added after installing Docker to grant the `user` permission to run Docker commands without needing to use `sudo` for every Docker operation.

### 9. Check if a Reboot is required (Optional):
```
[ -f /var/run/reboot-required ] && sudo reboot -f
```
The purpose of this command is to automatically reboot the system if a package or system update has been applied that requires a reboot to take effect. 

The existence of the `/var/run/reboot-required` file is often an indicator that such updates have been installed.

--- 

# Manage the Docker service

To manage the Docker service effectively on a Linux system, using a combination of commands like `systemctl` for controlling the service and `docker` for interacting with Docker containers and images.

Here are some common Docker service management tasks:

### 1. Start the Docker Service:
```
sudo systemctl start docker
```
This command starts the Docker service if it's not already running.

### 2. Stop the Docker Service:
```
sudo systemctl stop docker
```
This command stops the Docker service and halts all running containers.

### 3. Restart the Docker Service:
```
sudo systemctl restart docker
```
This command is used to restart the Docker service.

### 4. Check the Status of the Docker Service:
```
sudo systemctl status docker
```
This command provides information about the current status of the Docker service, including whether it's active or inactive.

### 5. Enable Docker at Boot:
```
sudo systemctl enable docker
```
To ensure that Docker starts automatically at system boot, you can enable it.

### 6. Disable Docker at Boot:
```
sudo systemctl disable docker
```
This command prevents Docker from starting automatically at system boot.

### 7. View Docker Service Logs:
```
journalctl -u docker
```
This will display the logs related to the Docker service.

### 8. Reload systemd Configuration:
After making changes to *systemd unit files*, you can reload the `systemd` configuration with:
```
sudo systemctl daemon-reload
```
---
# Docker Compose Installation

### 1. Update system:
```
sudo apt update
```

### 2. Install Docker Compose:
```
sudo apt-get install docker-compose-plugin
```

### 3. Check Docker Version:
```css
docker compose version
```

# Optional Method to install docker and docker compose

### 1. Add Docker's official GPG key
```
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

### 2. Set up the stable Docker repository
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### 3. Update your package index
```
sudo apt update
```

### 4. (Optional) Install Docker
```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 5. Enable Docker at Boot:
```
sudo systemctl enable docker
```
To ensure that Docker starts automatically at system boot, you can enable it.


