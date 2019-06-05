# Structure
The intermediate DB is more or less a SQL incarnation of an OSM file. 

It comprise five tables. Their structure are straightforward.
![intermediate database figure](http://ohdm.net/publicPictures/intermediate_database.png)

## Common columns
Nodes, ways and relations table contain data of nodes etc.
These three tables have several columns in common: First, they store 
data taken from osm file:

<table>
<tr><td>id</td><td>primary key</td></tr>
<tr><td>osm_id</td><td>the osm id</td></tr>
<tr><td>tstamp</td><td>timestamp (last change date)</td></tr>
<tr><td>classcode</td><td>foreign key referencing a row in OHDM classification table</td></tr>
<tr><td>otherclasscodes</td><td>osm objects can be of more than one map feature</td></tr>
<tr><td>serializedtags</td><td>tags from osm file</td></tr>
</table>

Secondly, each table has some flags which are used for the OHDM/OSM archive update.
<table>
<tr><td>ohdm_geom_id</td><td>ohdm id of a geometry that was produced from this osm entity (can be null)</td></tr>
<tr><td>ohdm_geom_type</td><td>geometry type (point, linestring, polygon</td></tr>
<tr><td>ohdm_object_id</td><td>ohdm id of an object that was produced from this osm entity (can be null)</td></tr>
<tr><td>geom_changed</td><td>geometry has changed since last update</td></tr>
<tr><td>object_changed</td><td>object has changed since last update</td></tr>
<tr><td>deleted</td><td>osm entity was deleted since last update</td></tr>
<tr><td>object_new</td><td>osm entity is new</td></tr>
<tr><td>valid</td><td>osm entity is valid and unchanged since last update</td></tr>
</table>

## Special columns

