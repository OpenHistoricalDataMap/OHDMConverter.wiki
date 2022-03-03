# install PostGIS
## **linux**
install PostGreSQl (2022-03-01)
```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-14
```
additionally install PostGIS `sudo apt-get install postgis`

---

## **windows & mac os**
download PostGreSQL https://www.postgresql.org/download/

Follow installation steps, but be sure to activate all components during installation

Password is important for later! Port can be left default (5432), but is also to remember. On completion the StackBuilder should be selected, but this can also be started manually.<br>
Requirements to install are: PostGIS under the Spatial Extensions category

During the installation of PostGIS some environment variables are requested, all of them should be activated. <br>
Afterwards the system should be restarted.

---

# initdb
If you want run multiple database server/cluster, you have to initialize them. <br>
In default there is a server namend main on port 5432. To additionally create PostgreSQL Cluster you need initdb and pg_ctl.<br>
to run initdb and pg_ctl, you can set the postgresql path to the PATH environmental variable or start this applications from the folder (e.g. <br>Linux standard: `usr/lib/postgresql/[version_number]/bin/initdb`, <br>Windows 10: `C:\Program Files\PostgreSQL\[versions_number]\bin\initdb.exe`)

in Linux it must be additionally noted that the initialization of the database must be done with the database SuperUser on the system <br>(e.g. with the the default user postgres `sudo -iu postgres`)

|   |   |
|---|---|
| initialize database   | `initdb -D [path/to/database] -U [database_user]` |
| start database cluster | `pg_ctl -D [path/to/database] -U [database_user] -o "-p [port_number]" start` |
| register as a service | `pg_ctl register -N [service_name] -D [path/to/database]` |

## for all debian like linux distros
### Create diffent cluster
```
pg_createcluster [postgresql_version_number] [clustername] -p [port]
pg_ctlcluster [postgresql_version_number] [clustername] start
systemctl enable postgresql@[postgresql_version_number]-[clustername].service
```
**NOTE:** it seems to be forbidden to use 'test' as cluster name 

---

# Allow remote access
In order to remotely access a PostgreSQL database, you must set the two main PostgreSQL configuration files:<br>
postgresql.conf, &nbsp;&nbsp;&nbsp; pg_hba.conf

in postgresql.conf line 60 &rarr; `listen_addresses = '*'`

to allow all devices there are connected with i.e. the HTW network<br>
add at the end of file pg_hba.conf &rarr; `host all all 141.45.0.0/16 md5`

the 2 files namend as same in each system

for the convertion additionally change all entries in row `METHOD` to `md5`

---

# manipulate database
Only the connection itself differs from system to system:

| Linux                                    | Windows 10                                               | Mac OS                                                          |
|------------------------------------------|----------------------------------------------------------|-----------------------------------------------------------------|
| `psql -p [port_number] -U [database_user]` | Windows key &rarr;<br> enter sql shell &rarr;<br> Open SQL Shell | open the Launchpad &rarr;<br> enter sql shell &rarr;<br> open SQL Shell |

---

For Windows 10 and Mac OS, the connectivity parameters must be set when starting the SQL Shell::<br>
**Server** database location <br>
**Database** connection to a database (initial start uses default "postgres")<br>
**Port** The port set in the installation<br>
**Username** default: "postgres", otherwise the previously created user with all rights<br>
**Password** The password set during installation

If all settings are set correctly, the new line `postgres=#` is the PostgreSQL shell Input.

---

create new database `CREATE DATABASE ohdm;`

connect to the new database `\c ohdm;`

install necessary extension:<br>
* `CREATE EXTENSION hstore`;
* `CREATE EXTENSION postgis`;

in addition change password: `ALTER USER [database_user] WITH PASSWORD '[database_user_password]';`


# OSM &rarr; Intermediate Database
`CREATE SCHEMA osm2inter;`
## create database connection file
> servername : your_server_dns_name or ip_address<br>
> portnumber : port_number<br>
> username : a user name with appropriate rights<br>
> pwd : user passwort <br>
> dbname : database name<br>
> schema : schema for intermediate database

## get osm file
OSM files can be exported via the official website https://www.openstreetmap.org/, <br>
but you have to pay attention to the size. <br>
To fetch larger OSM data, they must be fetched from the Planet OSM site <br>
https://planet.openstreetmap.org/. or<br>
https://download.geofabrik.de/europe/germany.html &larr; you need a converter for these files https://wiki.openstreetmap.org/wiki/Osmconvert

short:<br>
`wget https://download.geofabrik.de/europe/germany/berlin-latest.osm.pbf`<br>
`sudo apt install osmctools`<br>
`osmconvert berlin-latest.osm.pbf >berlin.osm`<br>

or download the bz2 container and extract it

## OHDMConverter
The OHDMConverter can be downloaded from the releases. <br>
https://github.com/OpenHistoricalDataMap/OHDMConverter/releases <br>
or with `wget https://github.com/OpenHistoricalDataMap/OHDMConverter/releases/download/v0.5.1/OHDMConverter_0_5_1.jar`


> install Java if necessary
>> linux
>> - OpenJDK https://wiki.ubuntuusers.de/Java/Installation/OpenJDK/
>> - Ocrale JDK (possible with login) https://www.oracle.com/java/technologies/downloads/

>> windows
>> - OpenJDK https://openjdk.java.net/
>> - Ocrale JDK (possible with login) https://www.oracle.com/java/technologies/downloads/#java11-windows

## JDBC (Java Database Connectivity) Driver
can be downloaded at https://jdbc.postgresql.org/download.html <br>
or with `wget https://jdbc.postgresql.org/download/postgresql-42.3.3.jar`

---
<br><br>
All the necessary components are now installed. The first conversion instruction can be followed.<br>
https://github.com/OpenHistoricalDataMap/OHDMConverter/wiki/O2I

---
<br><br>

## Known Errors and their fix
### authentication type 10
`The authentication type 10 is not supported. Check that you have configured the pg_hba.conf ... `

goto dircetory of PostGreSQL, for example: `'C:\Program Files\PostgreSQL\14\data'`<br>
* postgresql.conf change entry `password_encryption = scram-sha-256` to `password_encryption = md5`<br>
* pg_hba.conf change all entries in row 'METHOD' to md5

open a sql shell and change password: `ALTER USER [database_user] WITH PASSWORD '[database_user_password]';`

---