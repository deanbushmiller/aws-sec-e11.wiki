Welcome to the aws-sec-e11 wiki!

# Labs

## Authentication

### Prerequisite 

* 2 different SSH keys named: WEB GUAC
* default VPC
* Build Firewall Rules with open ports (to start) 0.0.0.0/0 80, 443, 22, 389

### EC2 host
* WEB server - Moodle bitnami
* WEB server - 
* GUAC server - base Ubuntu 24
> Install from https://github.com/itiligent/Guacamole-Installer
> ``wget https://raw.githubusercontent.com/itiligent/Guacamole-Install/main/1-setup.sh && chmod +x 1-setup.sh && ./1-setup.sh``
