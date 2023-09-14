1. Set up opt network
- ip
- NAT/DNS
- vrrp
2. Web02 setup
- httpd
- setup pages for web01 and web02
- configuration
3. HA Proxy
- Load balance web01+web02
- curl is helpful
- use ss -tlpn for ports
4. use keepalived 
5. update nat rules to point ha proxy to vrrp ip of HA proxy (10.0.6)