
==========================================================
SCRIPT ZABBIX 6.4.18 
==========================================================
* 
-- CONTAINER SERVER

docker run -it --name DC_zabbix64-18-server 
--restart always 
-p 10050:10050 
-p 10051:10051 
--link DC_zabbix64-agent2:zabbix-agent2 
--link DC_zabbix64-snmptraps:zabbix-snmptraps 
-e DB_SERVER_HOST="10.2.1.115" 
-e TZ=America/Sao_Paulo 
-e PHP_TZ="America/Sao_Paulo" 
-e POSTGRES_DB="db_zabbix" 
-e POSTGRES_USER="usr_zabbix" 
-e POSTGRES_PASSWORD="1W@#BVw44A" 
-e ZBX_HOUSEKEEPINGFREQUENCY=1 
-e ZBX_MAXHOUSEKEEPERDELETE=5000 
-e ZBX_TIMEOUT=30 
-e ZBX_CACHESIZE=2G 
-e ZBX_HISTORYINDEXCACHESIZE=2G 
-e ZBX_VALUECACHESIZE=1G 
-v /docker/dc/zabbix64-18_server/etc/zabbix:/etc/zabbix 
-v /docker/dc/zabbix64-18_server/alertscripts:/usr/lib/zabbix/alertscripts 
-v /docker/dc/zabbix64-18_server/externalscripts:/usr/lib/zabbix/externalscripts 
-v /docker/dc/zabbix64-18_server/modules:/var/lib/zabbix/modules 
-v /docker/dc/zabbix64-18_server/enc:/var/lib/zabbix/enc 
-v /docker/dc/zabbix64-18_server/snmptraps:/var/lib/zabbix/snmptraps 
-v /docker/dc/zabbix64-18_server/mibs:/var/lib/zabbix/mibs 
-d zabbix/zabbix-server-pgsql:6.4.18-ubuntu

-- CONTAINER WEB

docker run -it --name DC_zabbix64-18-web 
--restart always
-p 443:8443 
-p 80:8080 
-e ZBX_SERVER_HOST="10.2.1.118" 
-e TZ=America/Sao_Paulo 
-e PHP_TZ="America/Sao_Paulo" 
-e DB_SERVER_HOST="10.2.1.115" 
-e POSTGRES_DB="db_zabbix" 
-e POSTGRES_USER="usr_zabbix" 
-e POSTGRES_PASSWORD="1W@#BVw44A" 
-v /docker/dc/ssl/zabbix:/etc/ssl/nginx:ro 
-d zabbix/zabbix-web-nginx-pgsql:6.4.18-ubuntu

