# Standard replication
typically backups Backups
continuous, never old/always current.

slave
set slave to read only
make slave master
data is written to master node, then that data is reads onto the back up node(s)

# replication with load balancing
distribute read traffic to multiple backup servers

# Enhanced replication w/ Galera
- nodes are all connected and all read and write, no node is above any other node, techniclly every node is a master node in a Galera Cluster
- can scale easily
- All client traffic -> Load balancer -> data base nodes
- If data dosnt match between servers, alert is generated

# Galera Cluster Basic 
- look at most recent Galera (22.04 ubuntu)

Master configuration (standard replication)
- If master goes down, youll still be able to read data from backup but no new data can be written
- True multi master solution
- Rolling upgrade

- data dosnt belong to node, node belongs to data

- state transfer types
logical - `mysqldump`
physical - `rsync` (what will be used in lab

# whats needed in galera config:
**set bind address** setit to 0.0.0.0
**set default storage engine to innodb**

**set binary log format to row**
**enable error logging **

use ss command to figure out listening ports for troubleshooting

Galera config
point it to galera library
identify and enable galera
node and name address
state transfer method (rsync)
cluster name
start cluster, galera_new_cluster, systemctl start mariadb

-any thing ending in .cfg is conf.d folder of galera will be ran, check all those configfiles

Galera ports: MySQL default traffic 3306, galera cluster: tcp/udp 4567
incremental state integers 4444

- A cluster is multiple nodes combined, not standalone


- use haproxy, mysql and 

- Replication will be working if mysql has replication table, u1,u2,u3 will have all the same replication tables (my sql show status like wsrep_%
- run installer script, mariadb_secure_install after you setup cluster, the password setup on u1 should automatically transfer to u2 u3, setup haproxy frontend backend


part 2 of lab
python flask application

goal: user on wan users 1 ip addreess to load a site that interacts with database, redudancy throughout the rest of the network
SElinux, allow httpd permisssions to allow mysql 
ls -Z


