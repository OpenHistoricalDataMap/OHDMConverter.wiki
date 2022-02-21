First you have to confirm that you have installed postgresql: `psql -V`<br>
if you have not follow the first instruction steps on https://github.com/OpenHistoricalDataMap/OHDMConverter/wiki/Install-Guide

## Create a cluster in postgresql

`sudo pg_createcluster <postgresql_version> <name_of_the_cluster> -l path/to/logfile.log -p <port>`

to start this cluster on your maschine `sudo pg_ctlcluster <postgresql_version> <name_of_the_cluster> start`

or you can start all clusters `sudo service postgresql start`


## Connect to different cluster
login as postgres `sudo -iu postgres`

psql -p <port_of_the_cluster>

