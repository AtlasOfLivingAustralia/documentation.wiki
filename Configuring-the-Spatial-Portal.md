Let's configure your spatial portal to change menu items, base layers, WMS servers.

1. Configuration options
    1. Change default bounding box (see `defaultareas` in the config in `/data/spatial-hub/config/spatial-hub-config.yml`) -> see the default_areas section and specify your own coordinates, name, etc. These can be configured via [some ansible var](https://github.com/AtlasOfLivingAustralia/ala-install/blob/2efbcc4cef17bd9fd78a78926585048efd44872d/ansible/roles/spatial-hub/templates/spatial-hub-config.yml#L196). Then `service tomcat7 restart`. You can see the result by clicking on "Tools -> Add area report".
    3. Add your own WMS servers - (see `presetWMSServers` in the config in `/data/spatial-hub/config/spatial-hub-config.yml`)
![](/AtlasOfLivingAustralia/documentation/wiki/img/spatial-hub-config.png)
       If your json request ends with a 401-Unauthorized error, add your server host to the allowproxy line in `spatial-hub-config.yml`:

```
allowProxy:
        server:"spatial.l-a.site;data.auscover.org.au;data.auscover.org.au:80;geoserver.imos.org.au;www.ga.gov.au/gis;geofabric.bom.gov.au"
```

2. See [the spatial-hub README](https://github.com/AtlasOfLivingAustralia/spatial-hub) for skinning options for the Spatial Portal.
