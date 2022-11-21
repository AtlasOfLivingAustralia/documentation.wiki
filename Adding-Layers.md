## Introduction

In this page we document how to:
- Load a shapefile (polygon) spatial layer, and access it via web services and the spatial portal UI.
- Load a grid (raster) spatial layer, and access it via web services and the spatial portal UI.

## Load Shapefile into spatial service

1. Using a browser go to your: [http://spatial.l-a.site/ws](http://spatial.l-a.site/ws)
2. Upload shapefile (SHP) in zip file using the “Manage layer uploads”. Your shapefile should be zipped and contain at least `SHP`, `DBF`, `PRJ` and `SHX` files with a `ISO-8859-1` DBF charset (you can convert DBF charset [using libreoffice calc](https://gis.stackexchange.com/a/3663)), [more info](https://github.com/AtlasOfLivingAustralia/spatial-service/issues/142#issuecomment-571796518) about this charset issue and future support of other charsets. Verify that the DBF have some field with unique values (and if not, add it with QGis or similar). You can download an example shapefile [here](https://spatial.ala.org.au/ws/layers/view/more/a2000_global) or [here](https://drive.google.com/open?id=1PEZbm03yWBeC-PRzhKJYaAACXGz-Sf79). Also a `WGS84` `CSR` is highly recommended.
3. Wait until the upload is complete, create the “Layer” using the UI, and once the layer is loaded, continue with the next steps (verify the jobs in `/ws/` > `Background tasks`. 
4. View the `DBF` fields of the Shapefile by clicking on the map (this requires the `PRJ` file to included) - view the layers and click “edit layer”
5. Define one or “Fields” for your layer. These are the properties used in sampling. Make sure to:
    1. Select a sensible field from the layer. For this you use `libreoffice calc` to open the DBF and see the fields aka column names and values, so you can choose something like a region or country name, as is what name the user will see in each region of the layer. You can also use `qgis` and select some region to see the properties (field names and values).
    2. Change the display name. This is how the layer can be found in the spatial portal
    3. Edit the layer and set values for the properties `Classification1` and `Classification2`. This is visible in a tree hierarchy in the spatial portal
6. Monitor progress of Field generation using the “Tasks” UI. All these tasks are time consuming so, be patient.
7. Refresh intersect config: [http://spatial.l-a.site/ws/intersect/reloadConfig](http://spatial.l-a.site/ws/intersect/reloadConfig)
8. Verify the layer and fields in spatial service & `geoserver` and web services are working:
    1. Use the `geoserver` UI [http://spatial.l-a.site/geoserver](http://spatial.l-a.site/geoserver)
        1. Preview the layer in OpenLayers
        2. View configuration for layers (default username/password = admin/geoserver)
    2. Test the following JSON services:
        1. Check your layer appears in the layer list: [http://spatial.l-a.site/ws/layers](http://spatial.l-a.site/ws/layers)
        2. Check your field(s) appears in the fields list: [http://spatial.l-a.site/ws/fields](http://spatial.l-a.site/ws/fields)
        3. List the objects in the field [http://spatial.l-a.site/ws/objects/](http://spatial.l-a.site/ws/objects/)`<FIELD_ID>`
         - eg. [http://spatial.l-a.site/ws/objects/](http://spatial.l-a.site/ws/objects/)`cl10003`
        5. Retrieve the details of single object [http://spatial.l-a.site/ws/object/](http://spatial.l-a.site/ws/object/)`<OBJECT_ID>`
        6. Download the KML for an object: [http://spatial.l-a.site/ws/shape/kml/](http://spatial.l-a.site/ws/shape/kml/)`<OBJECT_ID>`
        7. Check point intersection works for your field(s) [http://spatial.l-a.site/ws/intersect/](http://spatial.l-a.site/ws/intersect/)`<FIELD_ID>/<LATITUDE>/<LONGITUDE>`
9. Test the uploaded layer in the spatial portal
    1. Use “Add to Map > Areas > Gazetteer Polygon”
    2. Use “Add to Map > Areas > Select from Polygon Layer”

### Symptom of a incorrectly or incompatible uploaded layer 

If you add some layer to the map, and you try to select a region by pressing a zoom icon, you should zoom to that region correctly:

![](/AtlasOfLivingAustralia/documentation/wiki/img/correct-layer.png)

but if instead you get a world image, it's an indication that something is not supported or correct in your layer (like some not supported projection and/or encoding):

![](/AtlasOfLivingAustralia/documentation/wiki/img/wrong-layer.png)

One way to fix this is to import your shapefiles into eg. [QGIS-desktop](https://www.qgis.org/en/site/forusers/download.html), then re-export them with new encoding (ISO-8859-1) and new Coordinate Reference System (EPSG:4326 - WGS 84, or just 'WGS84'):

![](/AtlasOfLivingAustralia/documentation/wiki/img/layers-wgs84.png)

Typical utf-8 issue:

![](/AtlasOfLivingAustralia/documentation/wiki/img/layers-utf8-issues.png)

### Copy your new layers to your `biocache-store`

With something like from your spatial VM:
``` 
scp -i your-ssh-key /data/spatial-data/layer/*{shp,dbf,prj,shx} ubuntu@your-biocache.l-a.site:/data/biocache/layers

TODO: Why do we do this? (Like: 'biocache sample uses layers files for sampling.')
```

## Load a grid file into spatial service

Examples can be downloaded from: [http://www.worldclim.org/current](http://www.worldclim.org/current). Look for the BioClim layers. You can get an example of grid layers [here](https://drive.google.com/open?id=1Slquk2wAR_tc0_xq4Mb9YtjzzSWH0Pnh). If you are only testing, use a 10 minute grid (smaller). *Note*: the zips from this website will fail. Uploads require a zip with a single set of `HDR`, `BIL`, `PRJ` and `bil.aux.xml` files).

But you can for example download `1.4` version from [http://worldclim.org/version1](http://worldclim.org/version1) like [http://biogeo.ucdavis.edu/data/climate/worldclim/1_4/grid/cur/prec_10m_bil.zip](http://biogeo.ucdavis.edu/data/climate/worldclim/1_4/grid/cur/prec_10m_bil.zip), unzip and zip again a single set of `.hdr` and `.bil` files, such as `prec1.hdr` and `prec1.bil` and then zip that up and use that file.

For [http://worldclim.org/version2](http://worldclim.org/version2), that is, `GeoTIFF` files, use [gdal_translate](https://gdal.org/programs/gdal_translate.html) before hand: `gdal_translate -of EHdr -ot Float32 wc2.0_bio_10m_01.tif wc2.0_bio_10m_01.bil`.

1. Using a browser go to your: [http://spatial.l-a.site/ws](http://spatial.l-a.site/ws) for the admin screen
2. Upload grid file (must contain `HDR`, `BIL` and `PRJ` files) in zip file using the “Manage layer uploads”. 
3. Create the “Layer” using the UI
4. Create a “Field” associated with this layer using the UI
5. Monitor progress of Field generation using the “Tasks”  UI
6. Refresh intersect config: [http://spatial.l-a.site/ws/intersect/reloadConfig](http://spatial.l-a.site/ws/intersect/reloadConfig)
7. Verify the layer and fields in spatial service & `geoserver` and web services are working:
    1. Use the `geoserver` UI [http://spatial.l-a.site/geoserver](http://spatial.l-a.site/geoserver)
        1. Preview the layer in OpenLayers
    2. Test the following `JSON` services:
        1. Check you layer appears in the layer list: [http://spatial.l-a.site/ws/layers](http://spatial.l-a.site/ws/layers)
        2. Check you field(s) appears in the fields list:	[http://spatial.l-a.site/ws/fields](http://spatial.l-a.site/ws/fields)
        3. Check point intersection works for your field(s) [http://spatial.l-a.site/ws/intersect/](http://spatial.l-a.site/ws/intersect/)`<FIELD_ID>/<LAT>/<LNG>`
