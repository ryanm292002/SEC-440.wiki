
[Project 2 reflection](https://github.com/ryanm292002/SEC-440/wiki/Reflections#project-2-reflection)

# Plan
1. Set up opt network (Operational/optional/ common term for network segment for network operations like load balancing)
- ip
- NAT/DNS (setup listening address for OPT, NAT source for OPT network to translate/masquerade to WAN network to reach network)) 
- vrrp (vrrp on vyos routers for opt)
2. Web02 setup 
- httpd
- setup pages for web01 and web02
- configuration
- FIREWALL RULES FOR HTPP/HTTPD 
3. HA Proxy
- Load balance web01+web02
- curl is helpful
- use ss -tlpn for ports
4. use keepalived 
5. update nat rules to point ha proxy to vrrp ip of HA proxy (10.0.6)

# Links to configs 
- [vyos1](https://github.com/ryanm292002/SEC-440/blob/main/project2/vyos1)
- [vyos2](https://github.com/ryanm292002/SEC-440/blob/main/project2/vyos2)
- [ha1](https://github.com/ryanm292002/SEC-440/tree/main/project2/ha1)
- [ha2](https://github.com/ryanm292002/SEC-440/tree/main/project2/ha2)
- web02



# HaProxy/Keepalived (ubuntu) 
https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/

# Extra stuff

`firewall-cmd --permanent --zone=public --add-service=http`
`firewall-cmd --permanent --zone=public --add-service=https`
`firewall-cmd --reload`

password reset (centos): https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/

