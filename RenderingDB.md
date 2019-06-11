# Introduction
Rendering DB is primary basis for Geoserver. It is also just as
source for generating mapnik rendering tables, stRDF and OSM 
files.

Rendering tables are redundant from information point of view.
All data are already in OHDM database. That's true. Even more,
OHDM tables are normalized. The problem is the huge amount of
data.

Rendering means: Producing tiles (technically: raster graphics
like jpeg, png) out of vector geometries. Rendering requires
data which are distributed over several tables in OHDM. Extracting
data from different tables for one entity is timecomsuning when
dealing with data of a whole planet. 

The following table describes usage and source of each column in
the rendering database.

<table>
<tr>
<td>point | line | polygon</td><td>geometry (depending on table, a point, line etc.)</td><td>from point, lines or polygon table</td>
</tr>
<tr>
<td>object_id</td><td>foreign key OHDM object table</td><td>from object_geometry table</td>
</tr>
<tr>
<td>geom_id</td><td>foreign key OHDM (points, lines or polygons) table - it is redundant: the actually geometry is alsoin this table</td><td>from object_geometry table</td>
</tr>
<tr>
<td>classid</td><td>foreign key OHDM classification table</td><td>from object_geometry table</td>
</tr>
<tr>
<td>subclassname</td><td>name (string) of this subclass</td><td>from classification table</td>
</tr>
<tr>
<td>tags</td><td>additional osm tags (can be null)</td><td>from object_geometry table</td>
</tr>
<tr>
<td>valid_since</td><td>valid from (date)</td><td>from object_geometry table</td>
</tr>
<tr>
<td>valid_until</td><td>valid until (date)</td><td>from object_geometry table</td>
</tr>
<tr>
<td>user_id</td><td>user id (see comments below) </td><td>from object_geometry table</td>
</tr>
<table>

## User ID
Up to three users can be involved in creating a single row in a rendering database.
Each row describes a relationship between an object and its geometry. Each information
can be created by an individual user. In OHDM, each table (object, geometries, object_geometry)
has its own user_id column. In OSM, all IDs are identical. Rendering tables only contain id
of user who described that relationship - to avoid confusion.
