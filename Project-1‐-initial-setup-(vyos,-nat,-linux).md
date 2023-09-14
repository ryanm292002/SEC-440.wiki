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



**NOTE**: in order to ssh into web01 (port 22), or access the webserver (port 80) from WAN you have to use the eth0 address from the VYOS routers/ the virtual IP setup. 

VYOS1 commands: <br>
`vyos@fw-ryan01:~$ show configuration commands` <br>
`set high-availability vrrp group LAN address 10.0.5.1/24` <br>
`set high-availability vrrp group LAN interface 'eth1'` <br>
`set high-availability vrrp group LAN vrid '10'` <br>
`set high-availability vrrp group WAN address 10.0.17.115/24` <br>
`set high-availability vrrp group WAN interface 'eth0'` <br>
`set high-availability vrrp group WAN priority '200'` <br>
`set high-availability vrrp group WAN vrid '20'` <br>
`set interfaces ethernet eth0 address '10.0.17.25/24'` <br>
`set interfaces ethernet eth0 description 'SEC350-WAN'` <br>
`set interfaces ethernet eth0 hw-id '00:50:56:a1:7d:33'` <br>
`set interfaces ethernet eth1 address '10.0.5.2/24'` <br>
`set interfaces ethernet eth1 hw-id '00:50:56:a1:fe:94'` <br>
`set interfaces loopback lo` <br>
`set nat destination rule 10 description 'port forward for web01'` <br>
`set nat destination rule 10 destination port '80'` <br>
`set nat destination rule 10 inbound-interface 'eth0'` <br>
`set nat destination rule 10 protocol 'tcp'` <br>
`set nat destination rule 10 translation address '10.0.5.100'` <br>
`set nat destination rule 20 description 'SSH into web01 from WAN'` <br>
`set nat destination rule 20 destination port '22'` <br>
`set nat destination rule 20 inbound-interface 'eth0'` <br>
`set nat destination rule 20 protocol 'tcp'` <br>
`set nat destination rule 20 translation address '10.0.5.100'` <br>
`set nat source rule 10 outbound-interface 'eth0'` <br>
`set nat source rule 10 source address '10.0.5.0/24'` <br>
`set nat source rule 10 translation address 'masquerade'` <br>
`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` <br>
`set service dns forwarding allow-from '10.0.5.0/24'` <br>
`set service dns forwarding listen-address '10.0.5.1'` <br>
`set service dns forwarding system` <br> 
`set service ssh listen-address '0.0.0.0'`  <br>
`set service ssh port '22'` <br>
`set system config-management commit-revisions '100'` <br>
`set system conntrack modules ftp` <br>
`set system conntrack modules h323` <br>
`set system conntrack modules nfs` <br>
`set system conntrack modules pptp` <br>
`set system conntrack modules sip` <br>
`set system conntrack modules sqlnet` <br> 
`set system conntrack modules tftp` <br>
`set system console device ttyS0 speed '115200'` <br>
`set system host-name 'fw-ryan01'` <br>
`set system login user vyos authentication encrypted-password '$upRubRe3B/6K9FQt$ZXVP/.iAp9W.yA8bnvEWm9jlSBfFL5.XHs3YK1er4Ax5ymuYew.tk9/TID86f8JCTYAC4V5F9IkSABD91El4s1'` <br>
`set system name-server '10.0.17.2'` <br>
`set system ntp server time1.vyos.net` <br>
`set system ntp server time2.vyos.net` <br>
`set system ntp server time3.vyos.net` <br>
`set system syslog global facility all level 'info'` <br>
`set system syslog global facility protocols level 'debug'` 



VYOS 2 commands: <br>
`set high-availability vrrp group LAN address 10.0.5.1/24` <br>
`set high-availability vrrp group LAN interface 'eth1'` <br>
`set high-availability vrrp group LAN vrid '10'` <br>
`set high-availability vrrp group WAN address 10.0.17.115/24` <br>
`set high-availability vrrp group WAN interface 'eth0'` <br>
`set high-availability vrrp group WAN vrid '20'` <br>
`set interfaces ethernet eth0 address '10.0.17.85/24'` <br>
`set interfaces ethernet eth0 hw-id '00:50:56:a1:8f:4a'` <br>
`set interfaces ethernet eth1 address '10.0.5.3/24'` <br>
`set interfaces ethernet eth1 hw-id '00:50:56:a1:f2:48'` <br>
`set interfaces loopback lo` <br>
`set nat destination rule 10 description 'port forward for web01 v2'` <br>
`set nat destination rule 10 destination port '80'` <br>
`set nat destination rule 10 inbound-interface 'eth0'` <br>
`set nat destination rule 10 protocol 'tcp'` <br>
`set nat destination rule 10 translation address '10.0.5.100'` <br>
`set nat destination rule 10 translation port '80'` <br>
`set nat destination rule 20 description 'SSH into web01 v2'` <br>
`set nat destination rule 20 destination port '22'` <br>
`set nat destination rule 20 inbound-interface 'eth0'` <br>
`set nat destination rule 20 protocol 'tcp'` <br>
`set nat destination rule 20 translation address '10.0.5.100'` <br>
`set nat destination rule 20 translation port '22'` <br>
`set nat source rule 10 outbound-interface 'eth0'` <br>
`set nat source rule 10 source address '10.0.5.0/24'` <br>
`set nat source rule 10 translation address 'masquerade'` <br>
`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` <br>
`set service dns forwarding allow-from '10.0.5.0/24'` <br>
`set service dns forwarding listen-address '10.0.5.1'` <br>
`set service dns forwarding system` <br>
`set service ssh listen-address '0.0.0.0'` <br>
`set system config-management commit-revisions '100'` <br>
`set system conntrack modules ftp` <br>
`set system conntrack modules h323` <br>
`set system conntrack modules nfs` <br>
`set system conntrack modules pptp` <br>
`set system conntrack modules sip` <br>
`set system conntrack modules sqlnet` <br>
`set system conntrack modules tftp` <br>
`set system console device ttyS0 speed '115200'` <br>
`set system host-name 'vyos'` <br>
`set system login user vyos authentication encrypted-password '$s.9Pi.rw4PVhL2S7$ZJlTFYwMj4EY7b8wTIa8xRav7eBuB8zMPJfYUmrf4FpFLsLLN8I1tNpy7m7lRocZVChQOO6V2MsrxYDW4UiTi/'` <br>
`set system login user vyos authentication plaintext-password ''` <br>
`set system name-server '10.0.17.2'` <br>
`set system ntp server time1.vyos.net` <br>
`set system ntp server time2.vyos.net` <br>
`set system ntp server time3.vyos.net` <br>
`set system syslog global facility all level 'info'` <br>
`set system syslog global facility protocols level 'debug'`

Testing (Deliverables):
Week 1 Tests
1. xubuntu-wan trace: `trace path -m 4 -b champlain.edu` 
2. xubuntu-lan trace: `trace path -m 4 -b champlain.edu`
3. 


Linux change passwd centos/ create new user:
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





