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
wg-quick up wg0
wg-quick down wg0

wg show to confirm the tunnel is working 





