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

### Nodes table
<table>
<tr><td>longitude</td></tr>
<tr><td>latitude</td></tr>
</table>


### Ways table
<table>
<tr><td>node_ids</td><td>node id in the same order as found in <nd> tags in the osm file</td></tr>
</table>

### Relations table
<table>
<tr><td>member_ids</td><td>member id in the same order as found in <member> tags in the osm file</td></tr>
</table>

### Waynodes
That table describes the n-m relation between ways and nodes
<table>
<tr><td>id</td><td>primary key</td></tr>
<tr><td>way_id</td><td>foreign key to ways table</td></tr>
<tr><td>node_id</td><td>foreign key to nodes table (nodes making up that way)</td></tr>
</table>

### Relationsmember
That table describes the n-m relation between relations and other entities
<table>
<tr><td>id</td><td>primary key</td></tr>
<tr><td>relation_id</td><td>foreign key to relations table (relation that is described)</td></tr>
<tr><td>node_id</td><td>foreign key to nodes table (node is part of the relation)</td></tr>
<tr><td>way_id</td><td>foreign key to ways table (way is part of the relation)</td></tr>
<tr><td>member_relation_id</td><td>foreign key to relations table (relation is part of the relation)</td></tr>
<tr><td>role</td><td>role played by node, way or relation in this relation</td></tr>
</table>




