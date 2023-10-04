# database clustering
(week 1)
1. setup data clustering (do this first then build application on the cluster)
2. load balance clustering (keepalived, add additional haproxy front end and back for the database servers, using different port for 10.0.6.10)
3. newer versions of mariadb have galera for clustering, simpler to setup
(week 2)
4. setup web application on the setup database


# Documentation used to setup mariadb:
https://www.server-world.info/en/note?os=Ubuntu_22.04&p=mariadb&f=1
setup mariadb galera:
https://www.server-world.info/en/note?os=Ubuntu_22.04&p=mariadb&f=5


# Checking for load balancing

I setup a statistics frontend on the loadbalancers which check for which devices are connected, since I put the 'check' option in the mysqlcluster haproxy config it checks for connection and u1,u2,u3 are all up
![image](https://github.com/ryanm292002/SEC-440/assets/71150667/4cff7ff4-51b8-4b21-a216-ca4b2c8842bb)


# Week 2
Setting up momota, a web analytics platform that utilizes my database

To set up Matomo on your CentOS web servers with database replication between the two CentOS servers, you can follow these steps. This setup involves using two CentOS web servers and a single replicated MySQL database on Ubuntu for data storage.

**On CentOS Web Servers:**

1. **Install Required Software:**

   Install the necessary software on your CentOS web servers, including a web server (e.g., Apache or Nginx), PHP, and PHP extensions:

   ```bash
   sudo yum install httpd php php-mysql php-gd php-xml
   ```

2. **Download and Install Matomo:**

   Download the Matomo package and unzip it in your web server's document root:

   ```bash
   wget https://builds.matomo.org/matomo.zip
   unzip matomo.zip -d /var/www/html/
   ```

3. **Configure Apache (or Nginx):**

   Configure your web server to serve Matomo. Create a virtual host configuration file and point it to the Matomo installation directory (e.g., `/var/www/html/matomo`). Make sure to configure the server to listen on an appropriate domain or IP address.

   For Apache:

   ```bash
   sudo nano /etc/httpd/conf.d/matomo.conf
   ```

   Example Apache virtual host configuration:

   ```apache
   <VirtualHost *:80>
       ServerName matomo.example.com
       DocumentRoot /var/www/html/matomo
       <Directory /var/www/html/matomo>
           AllowOverride All
       </Directory>
   </VirtualHost>
   ```

   For Nginx:

   ```bash
   sudo nano /etc/nginx/conf.d/matomo.conf
   ```

   Example Nginx server block configuration:

   ```nginx
   server {
       listen 80;
       server_name matomo.example.com;
       root /var/www/html/matomo;
       index index.php;
       location ~ \.php$ {
           include fastcgi_params;
           fastcgi_pass unix:/run/php-fpm/php-fpm.sock;
           fastcgi_index index.php;
           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
       }
   }
   ```

   Save the configuration files and reload your web server.

4. **Access Matomo Setup:**

   Open a web browser on one of your CentOS web servers and navigate to the domain or IP address where you configured Matomo. This is typically done by entering the URL in your browser's address bar. For example, if you configured Matomo to run on `matomo.example.com`, you would enter `http://matomo.example.com` into your web browser.

5. **Matomo Setup Wizard:**

   When you access the Matomo URL, you should be presented with the Matomo Setup Wizard in your web browser. This wizard will guide you through the process of configuring Matomo.

6. **Database Setup:**

   During the Matomo Setup Wizard, you will reach a step where you need to provide the database details. Since you want to replicate the database, you'll use the MySQL server running on your Ubuntu database server. Provide the following details:

   - **Database Server Hostname (or IP Address):** Enter the IP address or hostname of your Ubuntu database server.

   - **Database Name:** Enter the name of the database you created for Matomo on your Ubuntu database server (e.g., `matomo_db`).

   - **Database Username:** Enter the username you created for Matomo on your Ubuntu database server (e.g., `matomo_user`).

   - **Database Password:** Enter the password you set for the Matomo database user on your Ubuntu database server.

   - **Table Prefix (Optional):** You can specify a table prefix if you want to run multiple Matomo instances within the same database, each with its own set of tables. Otherwise, you can leave this field blank.

7. **Complete the Wizard:**

  ![image](https://github.com/ryanm292002/SEC-440/assets/71150667/56ea875b-5cb1-410d-8524-f5e8d03ea69d)

8. **Finish Installation:**

   Once you've provided all the required information and settings, the Matomo Setup Wizard will proceed with the installation process. It will create the necessary tables in your MySQL database on the Ubuntu server.

9. **Access Matomo Admin Interface:**

   After the installation is complete, you should be able to access the Matomo admin interface by going to the specified URL (e.g., `http://matomo.example.com`) in your web browser. Log in using the super user account credentials you provided during the setup.

10. **Configure Matomo:**

    In the Matomo admin interface, you can configure various settings, set up websites for tracking, and manage analytics data. Be sure to explore the admin interface and adjust the settings according to your specific needs.

With this setup, Matomo is installed on your CentOS web servers, and the data is stored in a single MySQL database running on your Ubuntu server. Replication is not involved in this configuration, as the database is hosted on a single server. If you want to set up database replication for high availability and data redundancy, you'll need to configure MySQL replication separately on your Ubuntu database server as described in the previous responses.

# how to upgrade php so I can access momota (web1,web2 were on php 5.4.16, momota requires at least 7.2.5)
https://www.ezeelogin.com/kb/article/12/how-to-upgrade-php-to-7-4-on-centos-7-393.html



# remove: mariadb setup
`root@www:~# [systemctl](https://www.server-world.info/en/command/html/systemctl.html) stop mariadb
`
`root@www:~# [rm](https://www.server-world.info/en/command/html/rm.html) -rf /var/lib/mysql/*
`
`root@www:~# mysql_install_db --datadir=/var/lib/mysql --user=mysql`
root@www:~# [systemctl](https://www.server-world.info/en/command/html/systemctl.html) start mariadb

# helpful links:
- https://webhostinggeeks.com/howto/how-to-configure-haproxy-for-mysql-load-balancing/ 
- https://bobcares.com/blog/mysql-load-balancing-with-haproxy/
- https://www.howtoforge.com/how-to-install-matomo-web-analytics-on-centos-7/
- https://www.rosehosting.com/blog/how-to-install-matomo-web-analytics-on-ubuntu-20-04/
- https://www.ezeelogin.com/kb/article/12/how-to-upgrade-php-to-7-4-on-centos-7-393.html