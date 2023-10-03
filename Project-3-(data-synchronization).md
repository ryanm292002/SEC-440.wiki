- database clustering

(week 1)
1. setup data clustering (do this first then build application on the cluster)
2. load balance clustering (keepalived, add additional haproxy front end and back for the database servers, using different port for 10.0.6.10)
3. newer versions of mariadb have galera for clustering, simpler to setup
(week 2)
4. setup web application on the setup database


Documentation used to setup mariadb:
https://www.server-world.info/en/note?os=Ubuntu_22.04&p=mariadb&f=1
setup mariadb galera:
https://www.server-world.info/en/note?os=Ubuntu_22.04&p=mariadb&f=5


# Checking for load balancing

I setup a statistics frontend on the loadbalancers which check for which devices are connected, since I put the 'check' option in the mysqlcluster haproxy config it checks for connection and u1,u2,u3 are all up
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/4cff7ff4-51b8-4b21-a216-ca4b2c8842bb)



how to upgrade php so I can access momota (web1,web2 were on php 5.4.16, momota requires at least 7.2.5)
https://www.ezeelogin.com/kb/article/12/how-to-upgrade-php-to-7-4-on-centos-7-393.html





remove: mariadb setup
`root@www:~# [systemctl](https://www.server-world.info/en/command/html/systemctl.html) stop mariadb
`
`root@www:~# [rm](https://www.server-world.info/en/command/html/rm.html) -rf /var/lib/mysql/*
`
`root@www:~# mysql_install_db --datadir=/var/lib/mysql --user=mysql`
root@www:~# [systemctl](https://www.server-world.info/en/command/html/systemctl.html) start mariadb