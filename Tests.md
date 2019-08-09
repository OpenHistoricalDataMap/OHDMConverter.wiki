The tests are based on the concept that if we build small osm files ourselves we know what will be imported or updated in the database when executing the Import/Update process. With that one needs to lern the how the data is supposed to look like in the database. After that step we have created Test Cases with the help of which we could create two OSM Maps for testing using JOSM. The first map is for the Import and the second one for the Update. Both maps are in test/resources here in Git Hub.

Due to some changes during the development of the Test Cases they start at number 4. Nodes, Ways, Polygons and Relations refer to the type of the OSM data. It is also important to keep in mind that OHDM doesn't delete data and instead the data is only marked with valid_since and valid_until to mark the timeframe of it's existence.

Test Cases:

* 04-TC Node unchanged
* 05-TC Node moved
* 06-TC Node deleted
* 07-TC Node Classification changed
* 08-TC Node Name changed (resulting in a different geoobject)
* 09-TC New Node added
* 10-TC Way unchanged
* 11-TC A Point of a Way moved
* 12-TC New Point added to an end of an existing Way
* 13-TC One Point of a Way deleted
* 14-TC New Point added in the middle of a Way
* 15-TC New Way added
* 16-TC Way deleted
* 17-TC Way Name changed (resulting in a different geoobject)
* 18-TC Way Classification changed
* 19-TC Polygon unchanged
* 20-TC Polygon deleted
* 21-TC New Polygon added
* 22-TC Points moved to make the Polygon larger
* 23-TC Whole Polygon moved
* 24-TC Point of a Polygon deleted
* 25-TC Polygon Classification changed
* 26-TC Polygon Name changed (resulting in a different geoobject)
* 27-TC New Point in Polygon added
* 28-TC Relation Classification changed
* 29-TC Relation Name changed (resulting in a different geoobject)
* 30-TC New Polygon added to the Relation
* 31-TC New Way added to the Relation
* 32-TC New Node added to the Relation
* 33-TC Way in the Relation changed
* 34-TC Polygon in the Relation changed
* 35-TC Node in the Relation changed
* 36-TC Polygon in Relation deleted
* 37-TC Node in Relation deleted
* 38-TC Way in Relation deleted
* 39-TC Relation unchanged