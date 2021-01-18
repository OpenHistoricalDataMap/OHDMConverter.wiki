# Produce RDF file for Fuseki GeoSPARQL server.

`java -classpath <your-jdbc-driver.jar> -jar OHDMConverter.jar -r rendering_parameter -f <filename.ttl>`

This command will produce a RDF turtle file with your chosen filename. This file can than be used in the Fuseki GeoSPARQL server.

# Setting up the Fuseki GeoSPARQL Server with your RDF turtle file

1. Download jena-fuseki-geosparql **TODO FILELINK NEEDS TO BE ADDED**
2. run `java -jar jena-fuseki-geosparql-3.14.0-SNAPSHOT.jar -rf <pathtofile/filename.ttl>` 

This will start your server with the default settings, you can add more arguments for further customization. 
Values you probably want to change are port(default: 3030), dataset name(default: ds) and loopback only(default true).
For that refer to the official Fuseki GeoSPARQL documentation https://jena.apache.org/documentation/geosparql/geosparql-fuseki 

To update your dataset you will have to restart the server with a new RDF turtle file following step 2.
