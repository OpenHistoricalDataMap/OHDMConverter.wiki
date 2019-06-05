# Structure
The intermediate DB is more or less a SQL incarnation of an OSM file. 

It comprise five tables. Their structure are straightforward.
![intermediate database figure](http://ohdm.net/publicPictures/intermediate_database.png)

Nodes, ways and relations table contain data of nodes etc.
These three tables have several columns in common:

<table>
<tr><td>id</td><td>primary key</td></tr>
<tr><td>osm_id</td><td>the osm id</td></tr>
<tr><td>tstamp</td><td>timestamp (last change date)</td></tr>
<tr><td>classcode</td><td>foreign key referencing a row in OHDM classification table</td></tr>
<tr><td>otherclasscodes</td><td>primary key</td></tr>
<tr><td>id</td><td>primary key</td></tr>
<tr><td>id</td><td>primary key</td></tr>
</table>