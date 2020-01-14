> ## repo_p145 – Grenada Walkability Index Computation
### Project p145 (Streetscapes). Algorithm repository 

In this report we document the computation of a walkability index by enumeration district for the small island developing state of Grenada. This will serve as a pilot test analysis for application to Barbados and neighbouring small island developing caribbean states. Data used in the current analysis was obtained form the [Caribbean Handbook on Risk Information Management GeoNode](http://charim-geonode.net/). The walkability index used for the analysis will be adapted from [Frank et al. 2005](https://www.ajpmonline.org/article/S0749-3797(04)00325-3/fulltext). Possible future applications will be linking with small area based socioeconomic status and key health outcomes if available using census data. 

The algorithms used for this analysis were developed in python for applications in ArcGIS and QGIS

For details of each algorithm in this project, see the Table below:

|Algorithm file|Description|
|---|---|
|`Gren_Walk_001`|Importing Grenada Shapefiles for analysis|
|`Gren_Walk_002`|Walkability Index Computation by EDs|