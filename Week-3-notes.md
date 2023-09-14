# HAProxy

- High Availability, most popular load balancer software (not hardware)
- Used by github, twitter, reddit
- Servers with 6-8 cores genrally can achieve 200,000 to 500,000 requests a second, usually run on linux (centos, rocky)
- Keepalived is a form of vrrp we will be using on the linux server level instead of vyos

- Manual Failover- may have to change dns records if one server does fail, con 
of this is you have to change dns records, caching could be another problem, changes on the backend dont instantly update for end users 

#  Keepalived (vrrp)
 alternative to manual failover, if both servers have same ip caching wont be issue

- A true high availability structure will have 2 HA proxy servers, with VRRP/keepalive setup on those to setup both full load balancing and redundancy 

