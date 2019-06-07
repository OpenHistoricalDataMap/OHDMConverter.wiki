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
<tr><td></td></tr>
<table>
