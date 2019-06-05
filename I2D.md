# Setting up an OHDM database with intermediate database

![I2O figure](http://www.ohdm.net/publicPictures/i2d.png)

A fresh OHDM instance is usually set up by a OSM file which was 
parsed into the intermediate database.

In this second step, geo objects, geometries and their relations are extracted from 
those original osm data. This process has three steps: processing nodes, ways and
relations.

The general idea is to split object descriptions and geometries to explicitly
express the [n-m-relationsship between object and geometries in each GIS](https://github.com/OpenHistoricalDataMap/OHDM-Documentation/wiki/OHDM-Data-Model)

A geo object is considered to be an entity with some attributes which describes somewhat on earth.
An object must have at least one attribute. Attributes are tags in OSM. 

A geometry is the pure vector geometry describing the shape of an object. There is no
geometry without an object.

In OSM, both concepts are combined.

<pre><code>
<node id="xx" lat=".." long=".."/>
</code></pre>

Is just a geometry. There are no object information. This entry is required to
be part of a way or relation.

<pre><code>
<node id="xx" lat=".." long="..">
<tag k=TODO v=TODO>
</node>
</code></pre>

TODO



1. Nodes are 