## Brief Discussion and Links to Resources

The sensitive data service is invoked during the **Processing** step in biocache (eg. biocache process -dr drXX).

Configuration details can be found in the README here: https://github.com/AtlasOfLivingAustralia/sds

More discussion about SDS is found here: https://confluence.csiro.au/display/CIU/Sensitive+Data+Handling

## Configure Sensitive Data Service (SDS)

## Configure Species Lists

## Configure Biocache to Invoke the Sensitive Data Service

In biocache config, (eg. /data/biocache/config/biocache-config.properties) set these values:

`sds.enabled=true`

`sds.url=https://sds.living-atlas.org`

`sds.spatial.layers=cl1,cl2,...,cln`