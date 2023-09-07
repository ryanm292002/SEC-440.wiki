VYOS router config:

What was added to each VYOS Router:
- IP configuration for Eth0 and Eth1 (LAN/WAN)
- Default Gateway (static route with next hop of 10.0.17.2)
- Nat Destination rule 10 "port forward for HTTP for web01" (Accessing web01 from WAN)
- Nat Destination rule 20 "port forward for SSH for web01" (SSH into LAN from WAN)
- Nat Source rule 10 (NAT translation from LAN to WAN) so LAN can access WAN/internet
- DNS forwarding, allowing from LAN to WAN
- Set SSH listening address as 10.0.17.25 on VYOS1(WAN interface address), 10.0.17.85 on VYOS2 (PORT 22)
- System name server = 10.0.17.2

**NOTE**: in order to ssh into web01 (port 22), or access the webserver (port 80) from WAN you have to use the eth0 address from the VYOS router. 

VYOS1 commands:


VYOS 2 commands

Linux change passwd centos/ create new user:
`add user ryan`
`passwd ryan`
`usermod -aG wheel ryan`

Vyos change passwd:
`configure`
`set system login user [username] authentication plaintext-password [password]`
`Commit`
`save`

Ubuntu Change passwd
`adduser ryan`
`usermod -aG sudo ryan`

helpful links:
https://docs.vyatta.com/en/supported-platforms/vrouter/configuration-vrouter/system-and-services/nat/nat-configuration-examples/masquerade-nat





