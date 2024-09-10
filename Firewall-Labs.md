# Add new security groups with no rules
* Names Bastion-Admin & WebSecurityGroup
* Bastion-Admin rules
>> inbound
>>> HTTP & HTTPS ::/0 & 0.0.0.0/0 (allow all web traffic to ipv4 and ipv6)
>>> SSH only from my IP (This is JIC we blow it up and need access)
>>> Allow All 52.14.61.158/32
>>> Allow All 52.14.61.158/32
>> outbound
>>> allow all from my IP
>>> allow all from WebSecurityGroup
* WebSecurityGroup rules
>> inbound



# firewall lab prebuilt
1. https://aws.amazon.com/blogs/security/hands-on-walkthrough-of-the-aws-network-firewall-flexible-rules-engine/
1. Do not download zip file in step 1. 
> You can use this one https://github.com/deanbushmiller/aws-sec-e11/blob/main/Labfiles/AWS-Network-Firewall-demo.yaml
> You must still download and upload
## wrong step info:
1. AT "To view the firewall’s alert logs"
1. select Log | Log insights ( NOT select Insights)
## new rules for GeoIP blocking
1. for testing use https://geotargetly.com/geo-browse
1. Copy the FQDN of your test site (from Make network connections to the web server) into the web page and choose United Kingdom from list of locations
1. As long as you are not in Great Britain this will work
1. Go back to step 6 and add another rule to staefulrulegroup
> drop tcp any any -> any any (msg:"GeoIP is GB, UK"; geoip:any,GB; sid:55555555; rev:1;)
5. on Geotargetly site click GO again
6. you can build your own rules using same as above with 2 letter country codes and http://www.geonames.org/countries/
## new DNS rules for blocking
> for details https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall-managed-domain-lists.html


## If you choose not to do part 2 right ways follow clean up
## After class do part 2 of the lab
