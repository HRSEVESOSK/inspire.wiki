Welcome to the HRSEVESO INSPIRE Wiki!

This Wiki provides the information about the Croatian Seveso establishments made available inline with the INSPIRE requirements for the interoperability.

This document aims to provide the short description of the proces transforming the Croatian Seveso establishement spatial data into the INSPIRE dataset, based on the [INSPIRE Production and industrial facility Data specification](https://inspire.ec.europa.eu/Themes/121/2892). 
1. For the input there has been used the shapefile with the Seveso establishments, downloaded from the Seveso download service ([http://pproo.azo.hr/geoserver/bifisic/ows?VERSION=2.0.0](http://pproo.azo.hr/geoserver/bifisic/ows?VERSION=2.0.0))
2. For the transformation process [Hale studio](https://www.wetransform.to/products/halestudio/) tool has been used.
3. Based on the [Hale studio mapping file](https://github.com/HRSEVESOSK/inspire/blob/master/hale_mapping_hr_establishments_project.halex) the new [hr_inspire_establishements.gml](https://github.com/HRSEVESOSK/inspire/blob/master/hr_inspire_establishements.gml) file has been generated.
4. In order to support publishing the transformed data also via INSPIRE download service GeoServer (App-Schema Datastore configuration) [xml file](https://github.com/HRSEVESOSK/inspire/blob/master/hr_seveso_inspire.xml) has been prepared. This approach supports pattern "SourceData->Hale->Geoserver". Example of the implementation is available via this [WFS GetFeatures for XML instance](http://klimeto.com:28081/ows?service=WFS&version=2.0&request=GetFeature&typeNames=pf:ProductionFacility&outputFormat=gml32&count=2000). Downloaded file can be loaded for example to the [QGIS desktop app](https://github.com/HRSEVESOSK/inspire/blob/master/201903019_01.png) to be displayed and used.

