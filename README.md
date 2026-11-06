# **chromebook-homelab**
This project used my old Acer Chromebook from school into a dedicated starter linux server using Abuntu. I wanted to use this server for self hosting applications such as home assistant, get used to systems administration, and have future access to virtual machines for extra practice.

**Hardware and Software**
 
- Acer R752T Chromebook
- Ubuntu Linux
  Applications
- Portainer
- Tailscale
- Homepage
- Uptime Kuma
- Home Assistant

## Project Implementation

**1. Operating system installation**

Wiped original chromeOS to Ubuntu Linux by replacing firmware with UEFI firmware and installing Ubuntu

**2. Containerized Applications**

Installed Docker and configured multiple services to run in containers. Used Portainer to manage containers and monitor resource usage.

**3. Remote Access**

Configured SSH and Tailscale to allow secure remote management of the server from other authorized devices.

**4. Troubleshooting**

- Resolved several problems during deployment, including:
- Docker container restart loops caused by file permission issues.
- Network connectivity problems affecting remote access.
- Service configuration issues involving Home Assistant.

## Skills Developed

- Linux installation and administration
- Docker container deployment and configuration
- Remote access and networking
- Service monitoring
- Troubleshooting and debugging

 ## Status

 Actively ongoing personal project with planned upgrades

 ## Project Screenshots

### Docker Container Management
![Portainer dashboard showing deployed containers](screenshots/portainer.png)

### Homelab Dashboard
![Homepage dashboard showing self-hosted services](screenshots/homepage.png)
