Connecting Amazon Virtual instance (Ubuntu 22.04) to our xubuntu-lan through a wireguard tunnel. 

# Step 1
- Create instance free ubuntu instance on AWS via EC2

# Step 2
- Create new key pair for wireguard, download the pem file to xbuntu lan, run chmod 400 on it

# Step 3
- Edit Firewall rule to allow udp 51900 as that port is used by wireguard

# Step 4
Install Wireguard on xbuntu lan aswell as your amazon ubuntu instance
`Sudo apt-get install wireguard`

# Step 5
Create key pairs on both aws and x-lan
`sudo -i`

`cd /etc`

`cd wireguard`

`wg genkey | sudo tee /etc/wireguard/private.key`

`sudo chmod go= /etc/wireguard/private.key`

`sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key`

# Step 6 
Configure Wireguard interfaces

AWS:
`ip link add dev wg0 type wireguard`

`ip address add dev wg0 10.0.101.1/24`

`wg set wg0 private-key /etc/wireguard/private.key`

`wg set wg0 listen-port 51900`

`ip link set wg0 up`


Xbuntu:
Same as AWS but change address to 1`0.0.101.2/24`


Check for interfaces with `wg` and `ip a`

# Step 7
Add xbuntu-lan as peer to aws ubuntu: (on aws ubuntu box run this command):
wg set wg0 peer [key] allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900

add aws ubuntu as peer to xbuntu-lan (on xbuntu box run this command):
wg set wg0 peer [key] allowed-ips 10.0.101.1/32 endpoint eec2-3-90-209-50.compute-1.amazonaws.com:51900


Xbuntu Config:
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/c988d72c-9d6a-4ad2-b956-78410e41fc40)

AWS ubuntu config:
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/be75b074-eac1-4b9d-b2f8-38312db421c1)

# Step 8

Save the wireguard config to a config file for ease of start/stop:
`wg showconf wg0 | tee /etc/wireguard/wg0.conf`

Add 10.0.101.1 under interface section of wg0.conf for AWS

Add 10.0.101.2 under interface section of wg0.conf for xbuntulan
# Step 9 Run this to sync the tunnel between the two end points:
`wg-quick up wg0`
`wg-quick down wg0`

`wg show` to confirm the tunnel is working 

Test 1: ssh from aws into xubuntu user
(just make sure ssh is allowed for firewall of xubuntu and security group of aws box)
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/3f539c05-7e6a-40be-954a-22639c840ee9)



TEST 2: Install apache2 on aws ubuntu and curl from xbuntu lan from arbitrary port (i chose 8120)
add index page to /var/www/html
run `chmod 644` on index file
edit ports.conf in /etc/apache2:
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/f931c840-4d41-47f4-a0b3-e9fd2da5ec07)
`run systemctl restart apache2`

![image](https://github.com/ryanm292002/SEC-440/assets/71150667/1f40d567-3cc7-4009-87a3-940027ced6c0)


Step 10 Create ip table post up and post down rules to allow aws to access web01 via port forwarding
1. edit wg0.conf on aws and on the allowed ips line, append to the line with a comma 10.0.5.0/24
2. add to aws:
`PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE `
`PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE `
3. add to xubuntu:
`PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE `
`PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE `

Step 11. Turn on port forwarding and restart wireguard on both servers:
sysctl -w net.ipv4.ip_forward=1 
sysctl -p
wg-quick up wg0
wg-quick down wg0
wg show

Test 3: access web01/02 from aws through portforwarding through xubuntu lan: (even though my matomo is broken it works)
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/3fa8f5ba-49a9-4c3c-8644-3435529eccd1)






