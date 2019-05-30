# OQ_Analysis - OpenStreetMap Quality Analysis Tool 
<img align="right" width="132" height="132" src="../tree/master/sql/img/OQi_132.png">

OQ_Analysis is free and OpenSource Project (GNU General Public License v3.0) for OpenStreetMap Analysis and data tranformation. PostgreSQL-PostGIS functions are available for various analysis, transformation and visualization tasks.

- [Building Analysis](/pierzen/OQ_Analysis/tree/master/sql/Analysis) Classify buildings (ie. orthogonal, irregular) and determines topological errors
- [Orthogonal Transformation Functions](/pierzen/OQ_Analysis/tree/master/sql/Orthogonal) Polygons Orthogonal transformations (Preliminary resuls)
- [OQ_sample_data.sql](/pierzen/OQ_Analysis/tree/master/sql/test/OQ_Sample_Data.sql) provides the postgis sample tables
- [OQ_Test1.sql](/pierzen/OQ_Analysis/tree/master/sql/test/OQ_Test1.sql) contains instructions for  tests and Orthogonalisation + GeoJSON visualisations.
- [GeoJson sample results](/pierzen/OQ_Analysis/tree/master/sql/test/geojson) to View Polygon geometries
- [Documentation](/pierzen/OQ_Analysis/tree/master/docs)

This Preliminary version of the Orthogonal function assures Way segments Rotation with ST_Rotation for Orthogonal transformation. More work needs to be done to avoid overlaps and assure more coherance with adjacent polygons. A function to merge adjacent buildings is available.  To first correct these contour angles migth be part of the solution for more coherence in dense urban areas.  We also investigate the possibility to integrate the POSTGIS Topological functions to assure this coherene with other objects in the vicinnity while keeping reference of individual nodes that are edited.

[OQ_test1.sql](/pierzen/OQ_Analysis/tree/master/sql/test/OQ_Test1.sql) contains instructions for the various functions, including to produce the Map visualisations in the  [Geojson folder](/pierzen/OQ_Analysis/tree/master/sql/test/geojson).  [OQ_Test1.log](../../tree/master/sql/test/OQ_Test1.log) includes Print data reports.

While testing scripts, the Result Windows (Geometry Viewer option), with tools such as PgAdmin4 or DBeaver, let's also look rapidly at geometries in the output report with an OSM background while processing the data.

------------------------------------------------------------------------------------------------

Prerequisites : See the [Installation page](/pierzen/OQ_Analysis/tree/master/docs/Installation.md).

------------------------------------------------------------------------------------------------
