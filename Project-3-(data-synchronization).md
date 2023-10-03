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





remove: mariadb setup
`root@www:~# [systemctl](https://www.server-world.info/en/command/html/systemctl.html) stop mariadb
`
`root@www:~# [rm](https://www.server-world.info/en/command/html/rm.html) -rf /var/lib/mysql/*
`
`root@www:~# mysql_install_db --datadir=/var/lib/mysql --user=mysql`
root@www:~# [systemctl](https://www.server-world.info/en/command/html/systemctl.html) start mariadb