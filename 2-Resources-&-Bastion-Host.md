## Preparing for the future lab now
> Some labs take a long time to initiate & they cost money
> Uf you jump to the Monitor lab - you will see these instructions again
> If you are going to do the Security Hub lab, you need to enable a few things now.
> Search and enable
>> AWS Config | 1-click enable | Confirm
>>> enable resource recording in AWS Config - Dashboard view | settings | Confirm recorder is on
>> AWS Security Hub | Go to Security Hub
>>> Enable AWS Foundational Security Best Practices v1.0.0
>>> UNCHECK EVERYTHING ELSE
>>> Enable Security Hub
* After you enable Security Hub, it can take up to 2 hours to see the results from security checks for the newly enabled standards. Until then, the controls have a status of "No data".

## Authentication

### Prerequisite 

* 3 different SSH keys named: WEB1 WEB2 GUAC
* default VPC
* Build Firewall Rules with open ports (to start) 0.0.0.0/0 80, 443, 22, 3389

### EC2 host (you do not care about front end configuration)
* WEB1 server - Moodle bitnami latest version 
>>t2.small
* WEB2 server - IIS  Windows Server 2012r2-24x7 Supported by Cognosys
>> t2.medium ( this will go slow and cost less)
* GUAC server - base Ubuntu 24
> Install from https://github.com/itiligent/Guacamole-Installer
* `wget https://raw.githubusercontent.com/itiligent/Guacamole-Install/main/1-setup.sh && chmod +x 1-setup.sh && ./1-setup.sh`

### Installation Configuration GUAC server
You need your Public IPv4 DNS name from EC2
YES for REVERSE proxy and TOTP

### Graphical GUAC configuration
> You will need:
>> view SSH key WEB
>> Ip addresses of both WEB
>> user names: NIX = bitnami WIN = Administrator
>> Password: WIN is revealed by EC2 check instance, click Connect | RDP Client tab | get password requires uploading web2 key file



