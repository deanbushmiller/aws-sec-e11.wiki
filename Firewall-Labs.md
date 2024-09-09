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
