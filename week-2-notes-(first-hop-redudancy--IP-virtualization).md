First hop= redundancy protocols- mechanisms that provides a backup default gateway/ method of still being able to carry out network activity 

- Multiple routers are configured to present illusion that theres a single router to the hosts on the lan

- By sharing IP and MAC, two routers can be one router

- redundancy protocol: determines which router is taking the active role for firewall services. Main router is called "master" router, others are backup, whichever has a higher priority is selected as the master router (200=master, 100=backup)

- FHRP options: HSRP (cisco), VRRP (open standard)

- 224 and higher for first octet= multicast (can be shared across devices), VRRP uses 224.0.0.18

-VRRP is IP protocol 112 - not tcp/udp (not a port)



