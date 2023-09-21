- database clustering

(week 1)
1. setup data clustering (do this first then build application on the cluster)
2. load balance clustering (keepalived, add additional haproxy front end and back for the database servers, using different port for 10.0.6.10)
3. newer versions of mariadb have galera for clustering, simpler to setup
(week 2)
4. setup web application on the setup database