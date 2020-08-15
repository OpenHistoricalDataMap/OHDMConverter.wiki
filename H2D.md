It is a two step process:
1. Import the external geometries into a postgis table
2. Import this table into the OHDM database.

Step 1 requires format specific database tools. Step 2 is done by our OHDMConverter.

# Step 1: Import external geometries
## Import Shapefiles
Use [shp2pgsql](https://postgis.net/docs/using_postgis_dbmanagement.html#shp2pgsql_usage) for this task. It produces statement which can be processed by [psql](https://www.postgresql.org/docs/9.2/app-psql.html).

Assumed there is a shapefile called _historicGeometries_ an import could look like this

```
shp2pgsql -s 4326 historicGeometries.dbf importSchema.historicGeometries > importCommands.sql
```
The spatial reference system should be set (in this case 4326). If not set, 4326 will be assumed. Geomtries will stored in table ```historicGeometries``` in schema ```importSchema``` Now, the commands must be executed with psql, e.g.

```
psql -d your_OHDM_DB -U your_user_name -f importCommands.sql
```
The geometries are in the database now. In the next and final step, they are to be imported into the OHDM DB.

# Step 2 Import into OHDM
[TODO]