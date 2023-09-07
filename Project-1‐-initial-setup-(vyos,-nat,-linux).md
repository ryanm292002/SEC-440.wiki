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

SET IPs
1. set interfaces ethernet eth0 description SEC350-WAN
2. set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 #sets default gateway
3. set interfaces ethernet eth1 address '192.168.0.1/24'
4. set system name-server 'address'

![image](https://github.com/ryanm292002/SEC-440/assets/71150667/34aeb0e3-c4b9-4991-bbd8-ee763015da49)



SET NAT:  (we are setting up nat from lan to wan so lan can connect to internet 
1.  set service nat source rule 10
2. set service nat source rule 10 source address 10.0.0.0/24 
3. set service nat source rule 10 outbound-interface eth0 (eth0 is the wan interface, going from lan to wan)
4. set service nat source rule 10 translation address masquerade

![image](https://github.com/ryanm292002/SEC-440/assets/71150667/e3a1248d-c438-486f-8256-e9b5a9c54d9e)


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





