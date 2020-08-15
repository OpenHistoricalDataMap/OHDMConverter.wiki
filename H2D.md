It is a two step process:
1. Import the external geometries into a postgis table
2. Import this table into the OHDM database.

Step 1 requires format specific database tools. Step 2 is done by our OHDMConverter.

# Import external geometries
## Import Shapefiles
Use [shp2pgsql](https://postgis.net/docs/using_postgis_dbmanagement.html#shp2pgsql_usage) for this task. 
Assumed there is a shapefile called _historicGeometries_ an import could look like this

```

```
