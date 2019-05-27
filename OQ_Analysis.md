# About OpenStreetMap Quality Analysis Tools 
<img align="right" width="132" height="132" src="../../tree/master/sql/img/OQi_132.png">

OQ_Analysis is free and OpenSource Project (GNU General Public License v3.0) for OpenStreetMap Analysis and data tranformation. PostgreSQL-PostGIS functions are available for various analysis, transformation and visualization tasks.

- [Building Analysis](../tree/master/sql/Analysis) Classify buildings (ie. orthogonal, irregular) and determines topological errors
- [Orthogonal Transformation Functions](../tree/master/sql/Orthogonal) Polygons Orthogonal transformations (Preliminary resuls)
- [OQ_sample_data.sql](../tree/master/sql/test/OQ_Sample_Data.sql) provides the postgis sample tables
- [OQ_Tests.sql](../tree/master/sql/test/OQ_Tests.sql) contains tests and example of Orthogonalisation, GeoJSON outputs.
- [GeoJson sample results](../tree/master/sql/test/geojson) to View Polygon geometries
- [Documentation](../tree/master/docs)

This Preliminary version of the Orthogonal function assures Way segments Rotation with ST_Rotation for Orthogonal transformation. More work needs to be done to avoid overlaps and assure more coherance with adjacent polygons. A function to merge adjacent buildings is available.  To first correct these contour angles migth be part of the solution for more coherence in dense urban areas.  We also investigate the possibility to integrate the POSTGIS Topological functions to assure this coherene with other objects in the vicinnity while keeping reference of individual nodes that are edited.

[Test.sql](../tree/master/sql/test/OQ_Tests.sql) contains instructions for the various functions, including to produce the Map visualisations in the  [Geojson folder](../tree/master/sql/test/geojson).  [OQ_Tests.log](../tree/master/sql/test/OQ_Tests) includes Print data reports.

 PgAdmin4 Result Window with the Geometry Viewer, let's also look rapidly at geometries in the output report while processing the data.

------------------------------------------------------------------------------------------------

The prerequisite to use the SQL scripts presented in this repository is to install a PostgreSQL / PostGIS database with the Osmosis PgSnapshot Database and import an OSM file into a PostgreSQL schema (See [PostGIS OSM Database with Osmosis PgSnapshot Schema](../tree/master/docs/PostGIS%20OSM%20Database%20with%20Osmosis%20PgSnapshot%20Schema.md)).
You also need to load and compile the various functions in the sql folder before running analysis.

------------------------------------------------------------------------------------------------
