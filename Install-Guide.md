# 1. install PostGIS
## 1.1 linux
install PostGreSQl (2022-03-01)
```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-14
```
additionally install PostGIS `sudo apt-get install postgis`

---

## 1.2 windows & mac os
download PostGreSQL https://www.postgresql.org/download/

Follow installation steps, but be sure to activate all components during installation

Password is important for later! Port can be left default (5432), but is also to remember. On completion the StackBuilder should be selected, but this can also be started manually.<br>
Requirements to install are: PostGIS under the Spatial Extensions category

During the installation of PostGIS some environment variables are requested, all of them should be activated. <br>
Afterwards the system should be restarted.

---

# 2. (optional) initdb
This chapter is used for initialisation for several clusters

## 2.1 Debian-like Linux and MacOS
|   |   |
|---|---|
| initialize database   | `pg_createcluster [postgresql_version_number] [clustername] -p [port]` |
| start database cluster | `pg_ctlcluster [postgresql_version_number] [clustername] start` |
| register as a service | `systemctl enable postgresql@[postgresql_version_number]-[clustername].service` |

**NOTE:** it seems to be forbidden to use 'test' as cluster name 

## 2.2 Windows
If you want run multiple database server/cluster, you have to initialize them. <br>
In default there is a server namend main on port 5432. To additionally create PostgreSQL Cluster you need initdb and pg_ctl.<br>
to run initdb and pg_ctl, you can set the postgresql path to the PATH environmental variable or start this applications from the folder (e.g. <br>Windows 10: `C:\Program Files\PostgreSQL\[versions_number]\bin\initdb.exe`)

|   |   |
|---|---|
| initialize database   | `initdb.exe -D [path\to\database] -U [database_user]` |
| start database cluster | `pg_ctl.exe -D [path\to\database] -U [database_user] -o "-p [port_number]" start` |
| register as a service | `pg_ctl.exe register -N [service_name] -D [path\to\database]` |

---

# 3. (optional) Allow remote access
In order to remotely access a PostgreSQL database, you must set the two main PostgreSQL configuration files:<br>
postgresql.conf, &nbsp;&nbsp;&nbsp; pg_hba.conf

these files can be found at Database installation location i.e.:
* **Windows**: `C:\Program Files\PostgreSQL\14\data`
* **Linux**: `/var/lib/postgresql/14/main`

in postgresql.conf line 60 &rarr; `listen_addresses = '*'`

to allow all devices there are connected with i.e. the HTW network<br>
add at the end of file pg_hba.conf &rarr; `host all all 141.45.0.0/16 md5`

the 2 files namend as same in each system

for the convertion additionally change all entries in row `METHOD` to `md5`

---

# 4. manipulate database
Only the connection itself differs from system to system:

| Linux                                    | Windows 10                                               | Mac OS                                                          |
|------------------------------------------|----------------------------------------------------------|-----------------------------------------------------------------|
| `psql -p [port_number] -U [database_user]` | Windows key &rarr;<br> type sql shell &rarr;<br> Open SQL Shell (psql) | open the Launchpad &rarr;<br> type sql shell &rarr;<br> open SQL Shell |

---

### For Windows 10 and Mac OS, the connectivity parameters must be set when starting the SQL Shell:
> **Server** database location <br>
> **Database** connection to a database (initial start uses default "postgres")<br>
> **Port** The port set in the installation<br>
> **Username** default: "postgres", otherwise the previously created user with all rights<br>
> **Password** The password set during installation

If all settings are set correctly, the new line `postgres=#` is the PostgreSQL shell Input.

---

create new database `CREATE DATABASE ohdm;`

connect to the new database `\c ohdm;`

install necessary extension:<br>
* `CREATE EXTENSION hstore;`
* `CREATE EXTENSION postgis;`

in addition change password: `ALTER USER [database_user] WITH PASSWORD '[database_user_password]';`


# 5. OSM &rarr; Intermediate Database
`CREATE SCHEMA inter;` after that you can close the SQL Shell

all followed files should be saved in the same folder
## 5.1 create database connection file
should be created as txt file
> servername : your_server_dns_name or ip_address<br>
> portnumber : port_number<br>
> username : a user name with appropriate rights<br>
> pwd : user passwort <br>
> dbname : database name<br>
> schema : schema for intermediate database
**NOTE**: in further instructions this file namend [schema]parameter

## 5.2 get osm file
OSM files can be exported via the official website https://www.openstreetmap.org/, <br>
but you have to pay attention to the size. <br>
To fetch larger OSM data, they must be fetched from the Planet OSM site <br>
https://planet.openstreetmap.org/. or<br>
https://download.geofabrik.de/europe/germany.html &larr; you need a converter for these files https://wiki.openstreetmap.org/wiki/Osmconvert

for example:
* Download osm file with the HTW Berlin area https://api.openstreetmap.org/api/0.6/map?bbox=13.52157,52.45568,13.52936,52.45923
* download pbf file and convert with https://wiki.openstreetmap.org/wiki/Osmconvert
    ```bash
    wget https://download.geofabrik.de/europe/germany/berlin-latest.osm.pbf
    sudo apt install osmctools
    osmconvert berlin-latest.osm.pbf >berlin.osm
    ```
* download the bz2 container and extract it like `bunzip2 -kf osm_file` or in Windows with 7zip

## 5.3 OHDMConverter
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

## 5.4 JDBC (Java Database Connectivity) Driver
can be downloaded at https://jdbc.postgresql.org/download.html <br>
or with `wget https://jdbc.postgresql.org/download/postgresql-42.3.3.jar`

---
# 6 Next steps
All the necessary components are now installed. The first conversion instruction can be followed.<br>
https://github.com/OpenHistoricalDataMap/OHDMConverter/wiki/O2I

---
<br><br>

## Known Errors and their fix
### authentication type 10
`The authentication type 10 is not supported. Check that you have configured the pg_hba.conf ... `

goto dircetory of PostGreSQL, for example: 
* **Windows**: `C:\Program Files\PostgreSQL\14\data`
* **Linux**: `/var/lib/postgresql/14/main`<br>

postgresql.conf change entry `#password_encryption = scram-sha-256` to `password_encryption = md5`<br>
pg_hba.conf change all entries in row 'METHOD' to md5

open a sql shell and change password: `ALTER USER [database_user] WITH PASSWORD '[database_user_password]';`

after that you have to restart the postgresql server:

**Linux**<br>
`systemctl restart postgresql@[postgresql_version_number]-[clustername].service`

**Windows**<br>
`pg_ctl.exe -D [path\to\database] restart`

**MacOS**<br>
`pg_ctl -D /usr/local/var/postgres restart`

---