# Create rendering tables

`java -classpath <your-jdbc-driver.jar> -jar OHDMConverter.jar -d ohdm_parameter -r rendering_parameter`

## Special parameter
Parameter `renderoutput` defines what tables are to be created.
There are some allowed values for this key:

<table>
<tr><td>generic (default)</td><td>For each feature map class three tables is created (one for each geometry type), e.g. 
highway_points, highway_lines, highway_polygons</td></tr>
<tr><td>all</td><td>Some feature classes are mixed to make defining styles less complex (this topic is under construction and consideration)</td></tr>
<tr><td>v1</td><td>Same as above. A set of tables are created which called version 1 (can and will be changed)</td></tr>
</table>

If you have any plans to write your own rendering styles, please contact us or feel free to add additional 
rendering output combinations. 