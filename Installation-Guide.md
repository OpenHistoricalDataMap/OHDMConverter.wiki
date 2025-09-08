Up-to-date information on the postgres installation process can be found on the [postgres website](https://www.postgresql.org/download/)

install [pg-admin](https://www.pgadmin.org/download/pgadmin-4-apt/)
<br/>create a db and make it a postGIS db:

install [PostGIS extension](https://postgis.net/documentation/getting_started/)

#todo - renew

This guide is intended as an instruction for the installation of a PostgreSQL database management system and the use of the OHDMConverter. 
The OHDMConverter serves as a tool to import geometric data in the form of osm files into the PostgreSQL database.
In order to be able to use the OHDMConverter completely, several tools are required, the installation of which is shown in the following.

>**NOTE**: Only Ubuntu 20.04 and Windows 10 have been successfully tested. Installation on a MacOS should work but without guarantee.

# 1. Installation database management system (DBMS)
First we need the dbms itself, in this case we use PostgreSQL as the database management system.
<details>
  <summary>Ubuntu 20.04</summary>
  
  Create the file repository configuration:

  ```
  sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
  ```

  Import the repository signing key:

  ```
  wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
  ```

  Update the package lists:
  ```
  sudo apt-get update
  ```

  Install the PostgreSQL.

  ```
  sudo apt-get -y install postgresql-14
  ```

  A server is also initialised within the installation. This server has the following values:
  * Name of the server: main
  * Port number: 5432
  * Name of the database: postgres
  * Name of the database owner: postgres

  In addition you have to install [PostGIS](https://postgis.net/): 
  ```
  sudo apt-get install postgresql-14-postgis-3
  ```
  PostGIS is a spatial database extender for PostgreSQL object-relational database. It adds support for geographic objects allowing location queries to be run in SQL.

</details>

<br><br>

<details>
  <summary>Windows 10</summary>

  Download PostgreSQL 14.2 &rarr; https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

  Start the installation of PostgresSQL.<br>
  First you have to set the Installation Directory, (default): `C:\Program Files\PostgreSQL\14`<br>
  Be sure the you have all Components selected:
  * PostgreSQL Server &rarr; this is the database management server itself
  * pgAdmin 4 &rarr; This GUI-based tool serves as an additional administrative interface for managing PostgreSQL
  * Stack Builder &rarr; This is used to install extensions for PostgreSQL.
  * Command Line Tools &rarr; We need this tool for the later setup of the database.

  Next, we need to define a directory where the data will be stored by the server,<br> (default): `C:\Program Files\PostgreSQL\14\data`<br>
  After that we have to assign a password for the superuser (postgres) of the database, i.e: `my_password`<br>
  We have to select the port number the server should listen on (default): `5432`<br>
  In addition, we can select the locale, but also leave it default.

  Now the installation of PostgreSQL should start. Once this is complete, the Stack Builder can be started directly. The Stack Builder can also be started manually afterwards.

  In the Stack Builder, the running PostgreSQL server must be selected. Here PostgreSQL 14 on port 5432.

  [PostGIS](https://postgis.net/) must be installed as an extension, this can be found under Spatial Extensions and the latest version should be selected:<br>
  _PostGIS 3.2 Bundle for PostgreSQL 14 (64bit) v3.2.0_ <br>
  Before the actual installation of PostGIS begins, the path for the downloaded files can be defined.<br>
  During the installation the path of the installation is requested, this can be the same as for PostgreSQL itself:<br>
  `C:\Program Files\PostgreSQL\14`.

  It also asks about setting up several environment variables, which should all be activated for the OHDM project.

  Afterwards the system should be restarted.
</details>

<br><br>

<details>
  <summary>MacOS</summary>
  
  Download PostgreSQL 14.2 &rarr; https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

  Start the installation of PostgresSQL.<br>
  First you have to set the Installation Directory, (default): `Library/PostgreSQL/14`<br>
  Be sure the you have all Components selected:
  * PostgreSQL Server &rarr; this is the database management server itself
  * pgAdmin 4 &rarr; This GUI-based tool serves as an additional administrative interface for managing PostgreSQL
  * Stack Builder &rarr; This is used to install extensions for PostgreSQL.
  * Command Line Tools &rarr; We need this tool for the later setup of the database.

  Next, we need to define a directory where the data will be stored by the server, (default): `Library/PostgreSQL/14/data`<br>
  After that we have to assign a password for the superuser (postgres) of the database, i.e: `my_password`<br>
  We have to select the port number the server should listen on (default): `5432`<br>
  In addition, we can select the locale, but also leave it default.

  Now the installation of PostgreSQL should start. Once this is complete, the Stack Builder can be started directly. The Stack Builder can also be started manually afterwards.

  In the Stack Builder, the running PostgreSQL server must be selected. Here PostgreSQL 14 on port 5432.

  PostGIS must be installed as an extension, this can be found under Spatial Extensions and the latest version should be selected:<br>
  _PostGIS 3.2 Bundle for PostgreSQL 14 (64bit) v3.2.0_ <br>
  Before the actual installation of PostGIS begins, the path for the downloaded files can be defined.<br>
  During the installation the path of the installation is requested, this can be the same as for PostgreSQL itself: `Library/PostgreSQL/14`.

  It also asks about setting up several environment variables, which should all be activated for the OHDM project.

  Afterwards the system should be restarted.

  **NOTE** No guarantee for functionality, as not tested
</details>

<br><br>

# 2. Setup the database
It is advantageous to have a project-specific database. This ensures the correct functioning of the OHDMConverter. In addition, a separate schema should be created within the database for each conversion. This example is limited to one additional creation of a schema.
<details>
  <summary>Ubuntu 20.04</summary>
  to start the PostgreSQL shell type: 

  `sudo -iu postgres psql -p [port_number] -U [database_user]`
  ```
  sudo -iu postgres psql
  ```
  &uarr; to connect with the default database: _main_ , on port: _5432_

  The shell should look like this: `postgres=#`

  create new database 
  ```
  CREATE DATABASE ohdm;
  ```

  connect to the new database 
  ```
  \c ohdm;
  ```

  install necessary extension:<br>
  * `CREATE EXTENSION hstore;` &larr; to store sets of key/value pairs within a single PostgreSQL value
  * `CREATE EXTENSION postgis;` &larr; in order to create this extension, postgis had to be installed first.<br>
  You can check if you have installed the necessary extension by typing `\dx`

  During installation, a password is set for the database user (default: postgres), but this is not known. The OHDMConverter needs the password to connect to the database. For this reason, the password must be set manually.<br>
  `\password [database_user]`
  ```
  \password postgres
  ```
  Enter a new password, e.g. `my_password` and enter it again.

  For the following conversion method, we need to create a schema in which the converted data is stored.<br>
  ```
  CREATE SCHEMA inter;
  ```

  after that the SQL Shell can be closed by typing `exit` or `CTRL+D`


</details>

<br><br>

<details>
  <summary>Windows 10</summary>
  
  to start the PostgreSQL shell: press the Windows key &rarr; type sql shell &rarr; Open SQL Shell (psql)

  now the following parameters are requested, which can be left as default with Enter:<br>
  **Server** `[localhost]:` Name of the Server or ip address , press Enter<br>
  **Database** `[postgres]:` Name of the database to connect , press Enter<br>
  **Port** `[5432]:` The port set in the installation , press Enter<br>
  **Username** `[postgres]:` a user name with appropriate rights , press Enter<br>
  **Password** You must enter the password set during installation and press the Enter.<br>
  (see Chapter 1: _Installation database management system (DBMS)_, if you followed completely this guide type `my_password`) 

  After that it should be displayed with psql the version number (14.2) and<br>
  the shell should look like this: `postgres=#`

  create new database 
  ```
  CREATE DATABASE ohdm;
  ```

  connect to the new database 
  ```
  \c ohdm;
  ```

  install necessary extension:<br>
  * `CREATE EXTENSION hstore;` &larr; to store sets of key/value pairs within a single PostgreSQL value
  * `CREATE EXTENSION postgis;` &larr; in order to create this extension, postgis had to be installed first.

  For the following conversion method, we need to create a schema in which the converted data is stored.
  ```
  CREATE SCHEMA inter;
  ```

  after that the SQL Shell can be closed by typing `exit` or press `Alt+F4`

</details>

<br><br>

<details>
  <summary>MacOS</summary>

  to start the PostgreSQL shell: open the Launchpad &rarr; type sql shell &rarr; open SQL Shell

  now the following parameters are requested, which can be left as default with Enter:<br>
  **Server** `[localhost]:` Name of the Server or ip address , press Enter<br>
  **Database** `[postgres]:` Name of the database to connect , press Enter<br>
  **Port** `[5432]:` The port set in the installation , press Enter<br>
  **Username** `[postgres]:` a user name with appropriate rights , press Enter<br>
  **Password** You must enter the password set during installation and press the Enter.<br>
  (see Chapter 1: _Installation database management system (DBMS)_, if you followed completely this guide type `my_password`)

  After that it should be displayed with psql the version number (14.2) and<br>
  the shell should look like this: `postgres=#`

  create new database 
  ```
  CREATE DATABASE ohdm;
  ```

  connect to the new database 
  ```
  \c ohdm;
  ```

  install necessary extension:<br>
  * `CREATE EXTENSION hstore;` &larr; to store sets of key/value pairs within a single PostgreSQL value
  * `CREATE EXTENSION postgis;` &larr; in order to create this extension, postgis had to be installed first.

  For the following conversion method, we need to create a schema in which the converted data is stored.
  ```
  CREATE SCHEMA inter;
  ```

  after that the SQL Shell can be closed by typing `exit`

  **NOTE** No guarantee for functionality, as not tested
  
</details>

<br><br>

# 3. Preparation for the conversions
In order to import an osm file into the OHDM database, several intermediate steps have to be processed. In the first conversion step, the OHDMConverter is used to fill an intermediate database with osm data. Several components are needed for this.

<details>
  <summary>Ubuntu 20.04</summary>

  First you should create a folder to store all components for the convertion at one place, i.e. <br> 
  * create a new folder `mkdir ~/convert`
  * change direction to the new folder `cd ~/convert`
  
  <br>

  ## 3.1 OHDMConverter
  The OHDMConverter can be downloaded from the [releases](https://github.com/OpenHistoricalDataMap/OHDMConverter/releases). <br>
  or with 
  ```
  wget https://github.com/OpenHistoricalDataMap/OHDMConverter/releases/download/v0.5.1/OHDMConverter_0_5_1.jar
  ```

  > install Java 11 if necessary
  > - OpenJDK https://wiki.ubuntuusers.de/Java/Installation/OpenJDK/
  > - Ocrale JDK (possible with login) https://www.oracle.com/java/technologies/downloads/
  
  <br>

  ---

  <br>

  ## 3.2 JDBC (Java Database Connectivity) Driver
  The JDBC driver is needed so that a Java application, like the OHDMConverter, can interact with a database.

  can be downloaded at https://jdbc.postgresql.org/download.html <br>
  or with 
  ```
  wget https://jdbc.postgresql.org/download/postgresql-42.3.3.jar
  ```
  **NOTE**: You must choose at least [Version 42.2.1](https://jdbc.postgresql.org/download/postgresql-42.2.0.jar)

  <br>

  ---

  <br>

  ## 3.3 Database parameter  
  All other instructions require a database parameter, for example for the conversion of osm data to the intermediate database an _intermediate_parameter_ .
  This parameter is to be provided as a .txt-file and must be structured as follows:

  create a new file: `nano interdb.txt`
  ```
  servername : localhost
  portnumber : 5432
  username : postgres
  pwd : my_password
  dbname : ohdm
  schema : inter
  ```

  <br>

  ---

  <br>

  ## 3.4 OSM file
  An .osm-flie is required for the conversion. A very small .osm-file can be downloaded from the following link.<br> 
  https://api.openstreetmap.org/api/0.6/map?bbox=13.52157,52.45568,13.52936,52.45923 <br>
  or with 
  ```
  wget -O map.osm "https://api.openstreetmap.org/api/0.6/map?bbox=13.52157,52.45568,13.52936,52.45923"
  ```
  This file contains the area of the HTW Berlin Campus Wilhelminenhof.


</details>

<br><br>

<details>
  <summary>Windows 10</summary>

  First you should create a folder to store all components for the convertion at one place, i.e. <br> 
  * Right-click on a blank space at your Desktop
  * select _New_ in the contextual menu and click _Folder_ 
  * As soon as you do that, Windows makes a new folder on your desktop. Name it as you like, i.e. `convert` and press Enter

  ## 3.1 OHDMConverter
  The OHDMConverter can be downloaded from the [releases](https://github.com/OpenHistoricalDataMap/OHDMConverter/releases). <br>
  or direct with https://github.com/OpenHistoricalDataMap/OHDMConverter/releases/download/v0.5.1/OHDMConverter_0_5_1.jar

  > install at least Java 11 if necessary
  > - OpenJDK https://openjdk.java.net/
  > - Ocrale JDK (possible with login) https://www.oracle.com/java/technologies/downloads/#java11-windows

  <br>

  ---

  <br>

  ## 3.2 JDBC (Java Database Connectivity) Driver
  The JDBC driver is needed so that a Java application, like the OHDMConverter, can interact with a database.

  can be downloaded at https://jdbc.postgresql.org/download.html<br>
  direct link for current [Version 42.3.3](https://jdbc.postgresql.org/download/postgresql-42.3.3.jar)

  **NOTE**: You must choose at least [Version 42.2.1](https://jdbc.postgresql.org/download/postgresql-42.2.0.jar)

  <br>

  ---

  <br>

  ## 3.3 Database parameter  
  All other instructions require a database parameter, for example for the conversion of osm data to the intermediate database an _intermediate_parameter_ .
  This parameter is to be provided as a .txt-file and must be structured as follows:

  go to your previous created folder `convert` and create a new .txt-file <br>
  * Right-click in the folder and go to New &rarr; Text Document
  * type `interdb` and press Enter
  * now open the `interdb.txt` file with double click or press Enter again, if the file is still selected.
  ```
  servername : localhost
  portnumber : 5432
  username : postgres
  pwd : my_password
  dbname : ohdm
  schema : inter
  ```

  <br>

  ---

  <br>

  ## 3.4 OSM file
  An .osm-flie is required for the conversion. A very small .osm-file can be downloaded from the following link.<br> 
  https://api.openstreetmap.org/api/0.6/map?bbox=13.52157,52.45568,13.52936,52.45923 <br>
  This file contains the area of the HTW Berlin Campus Wilhelminenhof.

</details>

<br><br>

<details>
  <summary>MacOS</summary>

  **FIXME**

  First you should create a folder to store all components for the convertion at one place, i.e. `convert`

  ## 3.1 OHDMConverter
  The OHDMConverter can be downloaded from the [releases](https://github.com/OpenHistoricalDataMap/OHDMConverter/releases). <br>
  or direct with `https://github.com/OpenHistoricalDataMap/OHDMConverter/releases/download/v0.5.1/OHDMConverter_0_5_1.jar`

  > install at least Java 11 if necessary

  <br>

  ---

  <br>

  ## 3.2 JDBC (Java Database Connectivity) Driver
  The JDBC driver is needed so that a Java application, like the OHDMConverter, can interact with a database.

  can be downloaded at https://jdbc.postgresql.org/download.html<br>
  direct link for current [Version 42.3.3](https://jdbc.postgresql.org/download/postgresql-42.3.3.jar)

  **NOTE**: You must choose at least [Version 42.2.1](https://jdbc.postgresql.org/download/postgresql-42.2.0.jar)

  <br>

  ---

  <br>

  ## 3.3 Database parameter  
  All other instructions require a database parameter, for example for the conversion of osm data to the intermediate database an _intermediate_parameter_ .
  This parameter is to be provided as a .txt-file and must be structured as follows:

  go to your previous created folder `convert` and create a new .txt-file
  ```
  servername : localhost
  portnumber : 5432
  username : postgres
  pwd : my_password
  dbname : ohdm
  schema : inter
  ```

  <br>

  ---

  <br>

  ## 3.4 OSM file
  An .osm-flie is required for the conversion. A very small .osm-file can be downloaded from the following link.<br> 
  https://api.openstreetmap.org/api/0.6/map?bbox=13.52157,52.45568,13.52936,52.45923 <br>
  This file contains the area of the HTW Berlin Campus Wilhelminenhof.

</details>

<br><br>

# 4. Perform first conversion

Make sure that all components (see Chapter 3: _Preparation for the conversions_) are in the same place/folder. If you have followed the instructions, you should have:
* one folder, like: `convert`
* in the folder there are 4 files, like:
    * OHDMConverter_0_5_1.jar
    * postgresql-42.3.3.jar
    * interdb.txt
    * map.osm

Now you can follow the first instruction to convert a .osm-file to the intermediate database.

open a terminal in the folder with the 4 files and type: 
```
java -p postgresql-42.3.3.jar -jar OHDMConverter_0_5_1.jar -o map.osm -i interdb.txt
```

for further instructions see: https://github.com/OpenHistoricalDataMap/OHDMConverter/wiki/O2I


<br><br>

---
---

# How to
<details>
<summary>Run multiple PostgreSQL server of one host</summary>

Sometimes it is necessary to have more than one PostgreSQL server instance on a system.  <br>
For example, on the OHM server runs two PostgreSQL instances, one to try out with the smaller dataset and the other with the planet.osm data. <br> The following instructions show how to instantiate another one on one system.<br>
The storage area of the database on the hard disk, i.e. the PostgreSQL server instance, is named **cluster** according to the SQL standard.

<details>
<summary>Ubuntu 20.04</summary>

|   |   |
|---|---|
| initialize database   | `pg_createcluster [postgresql_version_number] [clustername] -p [port]` |
|   | `pg_createcluster 14 example -p 5433` |
| start database cluster | `pg_ctlcluster [postgresql_version_number] [clustername] start` |
|   | `pg_ctlcluster 14 example start` |
| register as a service | `systemctl enable postgresql@[postgresql_version_number]-[clustername].service` |
|   | `systemctl enable postgresql@14-example.service` |

**NOTE:** it seems to be forbidden to use 'test' as cluster name

</details>

<br><br>

<details>
<summary>Windows 10</summary>

In default there is a server namend main on port 5432. To additionally create PostgreSQL Cluster you need _initdb_ and _pg_ctl_.<br>
You can run both executeble files from the folder (e.g. <br>`C:\Program Files\PostgreSQL\14\bin\`)

First, a new folder should be created. To do this, open Explorer and, for example, type in the location bar `%USERPROFILE%`
* Right-click on a blank space at your Desktop
* select _New_ in the contextual menu and click _Folder_ 
* As soon as you do that, Windows makes a new folder on your desktop. Name it as you like, i.e. `example` and press Enter.

|   |   |
|---|---|
| initialize database   | `initdb.exe -D [path\to\database]` |
|   | `initdb.exe -D %USERPROFILE%\example`  |
| start database cluster | `pg_ctl.exe -D [path\to\database] -o "-p [port_number]" -l logfile start` |
|   | `pg_ctl.exe -D %USERPROFILE%\example -o "-p 5433" -l %USERPROFILE%\example\example_cluster.log  start`  |
| register as a service | `pg_ctl.exe register -N [service_name] -D [path\to\database]` |
|   | `pg_ctl.exe register -N example -D %USERPROFILE%\example`  |

</details>

<br><br>

<details>
<summary>MacOS</summary>

**TODO**

</details>

</details>

<br>

---

<br>

<details>
<summary>Allow remote access</summary>

If the PostgreSQL database is running on a server, it should also be accessible from outside. To ensure this, 2 files must be edited. <br>
`postgresql.conf` &nbsp;&nbsp;,&nbsp;&nbsp; `pg_hba.conf`

these files can be found at Database installation location i.e.:
* **Linux**: `/etc/postgresql/14/main`
* **Windows**: `C:\Program Files\PostgreSQL\14\data`

change in `postgresql.conf`
| from | to |
|---|---|
|` listen_addresses = 'localhost'		# what IP address(es) to listen on;` | `listen_addresses = '*'		# what IP address(es) to listen on;` |

add at the end of `pg_hba.conf`
```
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     scram-sha-256
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             ::1/128                 scram-sha-256
```
the line
```
host    all             all             141.45.0.0/16           scram-sha-256
```

to allow all devices there are connected with i.e. the HTW network

</details>

<br>

---

<br>

<details>
  <summary>Get osm file</summary>

  ### openstreetmap
  OSM files can be exported via the official website<br>
  https://www.openstreetmap.org/, but you have to pay attention to the size.
  
  ---

  ### planet.osm
  To fetch larger OSM data, they must be fetched from the Planet OSM site <br>
  https://planet.openstreetmap.org/

  ---

  ### geofabrik
  On this page you can find geodata by continent, country or region 
  https://download.geofabrik.de

  ---

  ### convert osm.bz or osm.pbf to osm
  In order for the large data to be saved at all, the osm files must be saved in compressed form.
  However, such a compressed package must be decompressed so that one can work with the plain osm data.
  
  <details>
   <summary>Ubuntu 20.04</summary>

   #### _osm.bz_
   If you download for example 
   ```
   wget https://download.geofabrik.de/europe/germany/berlin-latest.osm.bz2
   ```
   now you can convert the osm.bz2 file to osm like
   ```
   bunzip2 -kf berlin-latest.osm.bz2
   ```
   <br><br>

   #### _osm.pbf_
   If you download for example 
   ```
   wget https://download.geofabrik.de/europe/germany/berlin-latest.osm.pbf
   ```

   You have to install an additionally converter
   ```
   sudo apt install osmctools
   ```

   now you can convert the osm.pbf file to osm like 
   ```
   osmconvert berlin-latest.osm.pbf >berlin.osm
   ```

  </details>

  <br><br>

  <details>
    <summary>Windows 10</summary>

   #### osm.bz
   If you download for example `https://download.geofabrik.de/europe/germany/berlin-latest.osm.bz2`<br>
   now you can decompress with [7zip](https://www.7-zip.org/)    

  </details>

</details>

<br><br>

---

# Known problems

<details>
<summary>authentication type 10</summary>

It may happen that an error occurs during the conversion:<br>
`The authentication type 10 is not supported. Check that you have configured the pg_hba.conf ... `

Make sure that all versions are correct:
* _PostgreSQL_: at least version 14
* _PostGIS_: at least version 3
* _Java_: at least version 11

for these versions the installation guide has been written and tested.

**NOTE**: Only for Ubuntu 20.04 and Windows 10

</details>