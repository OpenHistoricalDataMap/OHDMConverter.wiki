# install PostGreSQL
## linux
install PostGreSQl `sudo apt-get -y install postgresql`

additionally install PostGIS `sudo apt-get -y install postgis`

Register user postgres on the system as SuperUser `sudo -iu postgre`<br>
start PostGreSQL shell `psql`

---

## windows
download PostGreSQL https://www.postgresql.org/download/windows/

Follow installation steps, but be sure to activate all components during installation

Password is important for later! Port can be left default, but is also to remember. On completion the StackBuilder should be selected, but this can also be started manually. To install is: 
* JDBC Driver under the Database Drivers category 
* PostGIS under the Spatial Extensions category

During the installation of PostGIS some environment variables are requested, all of them should be activated. <br>
Afterwards the system should be restarted.

Located in the installation path C:\Program Files\PostgreSQL\14\scripts\runpsql.bat 

On Windows 10, it can also be started via search:<br>
Windows key &rarr; enter sql shell &rarr; Open SQL Shell (psql)

First settings:<br>
**Server** Server on which the database should be stored <br>
**Database** connection to a database (at first start at default "postgres")
for the first start)<br>
**Port** The port set in the installation<br>
**Username** At first start postgres, otherwise the created user with all rights<br>
**Password** The password set during installation

If all settings are set correctly, the new line `postgres=#` is the PostgreSQL shell Input.

---

## on the sql shell for each system
create new database `CREATE DATABASE ohdm;`

connect to the new database `\c ohdm;`

install necessary extension:<br>
* CREATE EXTENSION hstore;
* CREATE EXTENSION postgis;


# OSM &rarr; Intermediate Database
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
https://planet.openstreetmap.org/.

## OHDMConverter
The OHDMConverter can be downloaded from the releases. <br>
https://github.com/OpenHistoricalDataMap/OHDMConverter/releases


> install Java if necessary
>> linux
>> - OpenJDK https://wiki.ubuntuusers.de/Java/Installation/OpenJDK/
>> - Ocrale JDK (possible with login) https://www.oracle.com/java/technologies/downloads/

>> windows
>> - OpenJDK https://openjdk.java.net/
>> - Ocrale JDK (possible with login) https://www.oracle.com/java/technologies/downloads/#java11-windows

## JDBC (Java Database Connectivity) Driver
can be downloaded at https://jdbc.postgresql.org/download.html

---
<br><br>
All the necessary components are now installed. The first conversion instruction can be followed.<br>
https://github.com/OpenHistoricalDataMap/OHDMConverter/wiki/O2I