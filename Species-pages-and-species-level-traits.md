## Adding species lists

We can continue our basic configuration and use of our LA services, loading data into BIE and Species Lists tool.

1. Load DwCA with an extension into BIE using the admin interface at `/bie-index/admin`. An example DwCA archive is [here](https://drive.google.com/open?id=1zWsClOR9BLxt1owI2DRrFtwz0nG9nQIS). This is s subset of GBIF Backbone Taxonomy containing only Mammals. To load the archive, `scp` the file to `/data/bie/import/` of your server hosting your BIE service, and extract. Note: you made to change the permissions of the uploaded archive (`chown -R tomcat7:tomcat7 /data/bie/import/dwc-a`). Go to "DwCA Import" to import it. Once the `DwC` archive has loaded, you need to swap the `SOLR` cores using the `SOLR` web interface (see above for how to create SSH tunnel to see SOLR interface). In `SOLR` admin, chose “Core admin” and then select the BIE core and then the “swap” button. More info [[here|A-Guide-to-Getting-Names-into-the-ALA#step-4-import-into-the-bie]] and [[here|SOLR-Admin-Tasks]].
2. Upload a CSV of trait information into species lists list service. Mark the list as “Authoritative” for it to appear on species pages.
3. Use that species list in the spatial portal to load a number of species in one layer.
4. Index against the list.

## Selecting preferred images for species

We can also configure preferred Images of Species. This is a functionality that highlight images as "preferred" in species searches. 

That is basically a species list that "stores" all the species with preferred portal images. That species list can be configured in a global ansible variable `specieslist_preferredDruid`.

Searching for species, you can star a preferred image (that basically it adds it to that species list and it's the one that is shown first). 

![image](https://github.com/AtlasOfLivingAustralia/documentation/assets/180085/271227fd-2a22-4772-8fee-6c9a697967eb)

In ALA this list is this one:

- https://lists.ala.org.au/speciesListItem/list/dr4778
- https://lists.ala.org.au/speciesListItem/list/dr4778?q=Raven
- https://bie.ala.org.au/species/https://biodiversity.org.au/afd/taxa/713303da-f7b7-47a9-8ba1-2880941f9d28

You should add to your inventories something like (following the ALA example):
```
specieslist_preferredDruid=dr4778
specieslist_preferredListName=ALA Preferred Species Images
```

## Hidden images 

In `/data/bie-index/config/hidden-images-lists.json` you can set up a list with images to hide. See the [ALA hidden image list](https://lists.ala.org.au/speciesListItem/list/dr22612) for a sample. You can set up this list adding a file like `your-hidden-images-lists.json`  in your inventory directory with something like this JSON:

```
{
  "lists": [
    {
      "uid": "dr22612",
      "imageId": "image Id"
    }
  ]
}
```

Instead of `dr22612` you have to set up the list your created to mark images to hide in your lists tool.

And via inventory in your inventory like:

``` 
hidden_images_file=your-hidden-images-lists.json
```

## Wikipedia species page

Similarly, in `/data/bie-index/config/wiki-lists.json` you can set up a list of Wikipedia pages you want to link to your species. See the [ALA Species Wikipedia URL](https://lists.ala.org.au/speciesListItem/list/dr22613).

You can start such a list with something like:
```
scientificname,commonname,kingdom,url
Onopordum macracanthum Schousb.,cardo borriquero,plantae,hide

You can remove later that specie.