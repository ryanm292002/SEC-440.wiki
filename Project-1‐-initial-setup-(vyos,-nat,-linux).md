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

VYOS1 commands:

VYOS 2 commands:


**NOTE**: in order to ssh into web01 (port 22), or access the webserver (port 80) from WAN you have to use the eth0 address from the VYOS router. 

VYOS1 commands:
`vyos@fw-ryan01:~$ show configuration commands`
`set high-availability vrrp group LAN address 10.0.5.1/24`
`set high-availability vrrp group LAN interface 'eth1'`
`set high-availability vrrp group LAN vrid '10'`
`set high-availability vrrp group WAN address 10.0.17.115/24`
`set high-availability vrrp group WAN interface 'eth0'`
`set high-availability vrrp group WAN priority '200'`
`set high-availability vrrp group WAN vrid '20'`
`set interfaces ethernet eth0 address '10.0.17.25/24'`
`set interfaces ethernet eth0 description 'SEC350-WAN'`
`set interfaces ethernet eth0 hw-id '00:50:56:a1:7d:33'`
`set interfaces ethernet eth1 address '10.0.5.2/24'`
`set interfaces ethernet eth1 hw-id '00:50:56:a1:fe:94'`
`set interfaces loopback lo`
`set nat destination rule 10 description 'port forward for web01'`
`set nat destination rule 10 destination port '80'`
`set nat destination rule 10 inbound-interface 'eth0'`
`set nat destination rule 10 protocol 'tcp'`
`set nat destination rule 10 translation address '10.0.5.100'`
`set nat destination rule 20 description 'SSH into web01 from WAN'`
`set nat destination rule 20 destination port '22'`
`set nat destination rule 20 inbound-interface 'eth0'`
`set nat destination rule 20 protocol 'tcp'`
`set nat destination rule 20 translation address '10.0.5.100'`
`set nat source rule 10 outbound-interface 'eth0'`
`set nat source rule 10 source address '10.0.5.0/24'`
`set nat source rule 10 translation address 'masquerade'`
`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
`set service dns forwarding allow-from '10.0.5.0/24'`
`set service dns forwarding listen-address '10.0.5.1'`
`set service dns forwarding system`
`set service ssh listen-address '0.0.0.0'`
`set service ssh port '22'`
`set system config-management commit-revisions '100'`
`set system conntrack modules ftp`
`set system conntrack modules h323`
`set system conntrack modules nfs`
`set system conntrack modules pptp`
`set system conntrack modules sip`
`set system conntrack modules sqlnet`
`set system conntrack modules tftp`
`set system console device ttyS0 speed '115200'`
`set system host-name 'fw-ryan01'`
`set system login user vyos authentication encrypted-password '$upRubRe3B/6K9FQt$ZXVP/.iAp9W.yA8bnvEWm9jlSBfFL5.XHs3YK1er4Ax5ymuYew.tk9/TID86f8JCTYAC4V5F9IkSABD91El4s1'`
`set system name-server '10.0.17.2'`
`set system ntp server time1.vyos.net`
`set system ntp server time2.vyos.net`
`set system ntp server time3.vyos.net`
`set system syslog global facility all level 'info'`
`set system syslog global facility protocols level 'debug'`



`VYOS 2 commands:`
`set high-availability vrrp group LAN address 10.0.5.1/24`
`set high-availability vrrp group LAN interface 'eth1'`
`set high-availability vrrp group LAN vrid '10'`
`set high-availability vrrp group WAN address 10.0.17.115/24`
`set high-availability vrrp group WAN interface 'eth0'`
`set high-availability vrrp group WAN vrid '20'`
`set interfaces ethernet eth0 address '10.0.17.85/24'`
`set interfaces ethernet eth0 hw-id '00:50:56:a1:8f:4a'`
`set interfaces ethernet eth1 address '10.0.5.3/24'`
`set interfaces ethernet eth1 hw-id '00:50:56:a1:f2:48'`
`set interfaces loopback lo`
`set nat destination rule 10 description 'port forward for web01 v2'`
`set nat destination rule 10 destination port '80'`
`set nat destination rule 10 inbound-interface 'eth0'`
`set nat destination rule 10 protocol 'tcp'`
`set nat destination rule 10 translation address '10.0.5.100'`
`set nat destination rule 10 translation port '80'`
`set nat destination rule 20 description 'SSH into web01 v2'`
`set nat destination rule 20 destination port '22'`
`set nat destination rule 20 inbound-interface 'eth0'`
`set nat destination rule 20 protocol 'tcp'`
`set nat destination rule 20 translation address '10.0.5.100'`
`set nat destination rule 20 translation port '22'`
`set nat source rule 10 outbound-interface 'eth0'`
`set nat source rule 10 source address '10.0.5.0/24'`
`set nat source rule 10 translation address 'masquerade'`
`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
`set service dns forwarding allow-from '10.0.5.0/24'`
`set service dns forwarding listen-address '10.0.5.1'`
`set service dns forwarding system`
`set service ssh listen-address '0.0.0.0'`
`set system config-management commit-revisions '100'`
`set system conntrack modules ftp`
`set system conntrack modules h323`
`set system conntrack modules nfs`
`set system conntrack modules pptp`
`set system conntrack modules sip`
`set system conntrack modules sqlnet`
`set system conntrack modules tftp`
`set system console device ttyS0 speed '115200'`
`set system host-name 'vyos'`
`set system login user vyos authentication encrypted-password '$s.9Pi.rw4PVhL2S7$ZJlTFYwMj4EY7b8wTIa8xRav7eBuB8zMPJfYUmrf4FpFLsLLN8I1tNpy7m7lRocZVChQOO6V2MsrxYDW4UiTi/'`
`set system login user vyos authentication plaintext-password ''`
`set system name-server '10.0.17.2'`
`set system ntp server time1.vyos.net`
`set system ntp server time2.vyos.net`
`set system ntp server time3.vyos.net`
`set system syslog global facility all level 'info'`
`set system syslog global facility protocols level 'debug'`



`Linux change passwd centos/ create new user:`
``add user ryan``
``passwd ryan``
``usermod -aG wheel ryan``

`Vyos change passwd:`
``configure``
`set system login user [username] authentication plaintext-password [password]`
`Commit`
`save`

Ubuntu Change passwd
`adduser ryan`
`usermod -aG sudo ryan`

helpful links:
https://docs.vyatta.com/en/supported-platforms/vrouter/configuration-vrouter/system-and-services/nat/nat-configuration-examples/masquerade-nat





