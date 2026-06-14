> ⚠️ **Note:** Steps 1–4 on this page (Collectory configuration of provider codes, institutions, and collections) apply to all Living Atlas deployments.
> Step 5 (processing and indexing) describes the legacy `biocache-store` approach.
> For new installations, use [pipelines](Pipelines-process-overview) for data processing instead of biocache commands.

* [Introduction](#introduction)
* [Overview](#overview)
* [STEP 1: Find DwC-A Provider Values (institutionCode and collectionCode) in occurrence dataset](#step-1-find-dwc-a-provider-values-institutioncode-and-collectioncode-in-occurrence-dataset)
  * [Option 1: Using a spreadsheet (<em>solution use on GBIF France portal</em>)](#option-1-using-a-spreadsheet-solution-use-on-gbif-france-portal)
  * [Option 2: Using the command line](#option-2-using-the-command-line)
  * [Option 3: Looking at logs during biocache indexing](#option-3-looking-at-logs-during-biocache-indexing)
* [STEP 2: Create Institutions and/or Collections (if they do not exist)](#step-2-create-institutions-andor-collections-if-they-do-not-exist)
* [STEP 3: Add Provider Codes and Map Provider Codes in your LA Collectory](#step-3-add-provider-codes-and-map-provider-codes-in-your-la-collectory)
* [STEP 4: Add Record Consumers for Data Resources](#step-4-add-record-consumers-for-data-resources)
* [STEP 5: Re-process and re-index in biocache](#step-5-re-process-and-re-index-in-biocache)
* [Example](#example)
* [Testing](#testing)
* [In case don't have collectionCode in your datasets](#in-case-dont-have-collectioncode-in-your-datasets)
* [Missing mappings](#missing-mappings)
## Introduction

Data mappings link Institutions and/or Collections in your LA Collectory with DwC-A `institutionCode` and `collectionCode` values in Occurrence records so that Data Resources are linked with their respective LA entities when ingested by biocache. We explain here how to map `institutionCode` and `collectionCode` in our DwC-A occurrences files to Institutions and Collections in the LA Collectory service, so that records and counts are associated with them in the Collectory service.

To form these links we map `institutionCode` and `collectionCode` acronym values in our DwC-A dataset with their equivalent Collections and Institutions in the LA Collectory.

NOTE: Here, we refer to Institutions and Collections collectively as ‘Providers’, which are not the same as and should not be confused with LA ‘dataProviders’.

These links are all optional:

- Some Living Atlases are not using Data Providers 
- LAs which are largely connecting specimen data, and similarly some Living Atlases which are largely observational aren't using Institutions…

## Overview

1. Create LA Provider Codes from Provider values in incoming DwC-A datasets
2. Create target LA Providers (Institutions and Collections having UIDs in your LA)
3. Map incoming Provider Codes to target LA Providers using LA Provider Maps
4. Flag target LA Providers as Record Consumers in LA Data Resources
5. Process/Index LA Data Resource in biocache store

## STEP 1: Find DwC-A Provider Values (institutionCode and collectionCode) in occurrence dataset

To create the Provider Map below, we first need to know what Provider values are in the incoming datasets. These values do not necessarily map to values in the LA Collectory, and biocache doesn't automatically detect them even if they are the same.

There are several ways to obtain a list of acronyms to be added as LA Provider Codes:

### Option 1: Using a spreadsheet (_solution use on GBIF France portal_)

- Download occurrence DwC-A to a local file
- Open the file using Excel
- Get unique values from columns `institutionCode` and `collectionCode`

__IMPORTANT :__ works with resources having a number of occurrences lower than the maximum number of lines in Excel (around 1 million)

### Option 2: Using the command line

```
# Imagine that the institutionCode is in the 3rd column and collectionCode in the 4th

export INST_IDX=3
export COLL_IDX=4
echo "Institution codes:"
cat occurrence.txt | tail -n +2 | awk -F"	" -v a="$INST_IDX" '{print $a}' | sort | uniq
echo "Collection codes:"
cat occurrence.txt | tail -n +2 | awk -F"	" -v a="$COLL_IDX" '{print $a}' | sort | uniq
```

The `-F` indicates the field separator so can be a `TAB` (introduced in `bash` with `Ctlr-v + TAB`) a comma or whatever field separator you are using.

### Option 3: Looking at logs during biocache indexing

If you have [logger warns](https://github.com/AtlasOfLivingAustralia/biocache-store/blob/e4e18e8897d815941c4ea2c0da9dd9d4c9ce880a/src/main/scala/au/org/ala/biocache/load/DwCALoader.scala#L357) enabled you can see the codes during a first re-index, with lines like:
```
INFO : [DataLoader] - The current institution codes for the data resource

INFO : [DataLoader] - The current collection codes for the data resource
```


## STEP 2: Create Institutions and/or Collections (if they do not exist)

- Create LA Institutions that correspond to the institutionCode Provider Values found in STEP 1 above.

`https://collectory.URL_to_your_LA_portal/institution/list`

- Create LA Collections that correspond to the collectionCode Providers values found in STEP 1 above.

`https://collectory.URL_to_your_LA_portal/collection/list`

## STEP 3: Add Provider Codes and Map Provider Codes in your LA Collectory

Using the list of institutionCodes and collectionCodes found in STEP 1 above, we create those tokens as Provider Codes and map them with Provider Maps to entities having UIDs in our LA Collectory.

If the provider codes do not exist, enter them using “Manage provider codes” page:

`https://collectory.URL_to_your_LA_portal/providerCode/list`

To avoid pagination and get a longer list, you can type something like:

`https://collectory.URL_to_your_LA_portal/providerCode/list?offset=0&max=100`

Using Provider Codes created above, show a list and create/update provider maps between LA Provider Codes and LA Institutions and/or Collections on the following pages:

`https://collectory.URL_to_your_LA_portal/providerMap/list`

You can also get a longer list with:

`https://collectory.URL_to_your_LA_portal/providerMap/list?sort=id&max=100&offset=0&order=asc`


## STEP 4: Add Record Consumers for Data Resources

If you haven’t already (and before ingesting with biocache) create an LA Data Resource for the incoming dataset and configure it to enable Provider Map linking of data.

If the dataResource is linked to a collection:

- https://collectory.URL_to_your_LA/dataResource/editConsumers/drXXX?source=co

You should see a list of available LA Collections. Drag Collection(s) into the ‘Record Consumers’ box. Update and verify.

Link the dataResource to an institution :

- https://collectory.URL_to_your_LA/dataResource/editConsumers/drXXX?source=in

You should see a list of available LA Institutions. Drag Institution(s) into the ‘Record Consumers’ box. Update and verify.


## STEP 5: Re-process and re-index in biocache

```
biocache process -dr drXXX
biocache index -dr drXXX
```

Or
`biocache ingest -dr drXXX`


## Example

Lets use this dataResource as example:

https://colecciones.gbif.es/public/show/dr684

First we get the field inst/col indexes (see that index starts in zero):

```
egrep "<id index|institutionCode|collectionCode" meta.xml
<id index="0" />
<field index="6" term="http://rs.tdwg.org/dwc/terms/institutionCode"/>
<field index="7" term="http://rs.tdwg.org/dwc/terms/collectionCode"/>
```

And now we get the codes, printing that fields (but now we use the index + 1 in `awk`), sorting and getting unique values:

```
$ export INST_IDX=7
$ export COLL_IDX=8
$ cat occurrence.txt | tail -n +2 | awk -F"	" -v a="$INST_IDX" '{print $a}' | sort | uniq
IEOCA
$ cat occurrence.txt | tail -n +2 | awk -F"	" -v a="$COLL_IDX" '{print $a}' | sort | uniq
IEO
```

So in:

https://colecciones.gbif.es/providerCode/list?offset=0&max=100

we look for `IEOCA` and `IEO` if they don't exist we create it:

![image](https://user-images.githubusercontent.com/180085/232781227-bb08a1bb-979b-49d2-b5e0-66efdaed2120.png)

And now the provider map:

https://colecciones.gbif.es/providerMap/list?sort=id&max=100&offset=0&order=desc

![provider map](/AtlasOfLivingAustralia/documentation/wiki/img/providerMap.png)

Later we go to the collectory data resource, in our example:

https://colecciones.gbif.es/dataResource/show/dr684

and we set the record consumers

![record consumers](/AtlasOfLivingAustralia/documentation/wiki/img/recordConsumers.png)

## Testing

Your can check if some institution and collection well mapped (*):

`https://collections.ala.org.au/ws/lookup/inst/<institutionCode>/coll/<collectionCode>`

For instance:

https://colecciones.gbif.es/lookup/inst/IEOCA/coll/IEO

And via the ws check the `linkedRecordConsumers`, in our example:

https://colecciones.gbif.es/ws/dataResource/dr684

And `recordsProviderMapping` in:

https://colecciones.gbif.es/ws/collection/co245

```json
{
  "provider": {
  "name": "GBIF ES IPT",
  "uri": "https://colecciones.gbif.es/ws/dataProvider/dp2",
  "uid": "dp2"
},
"institution": {
  "name": "Instituto Español de Oceanografía. Centro Oceanográfico de Canarias",
  "uri": "https://colecciones.gbif.es/ws/institution/in105",
  "uid": "in105"
},
"linkedRecordConsumers": [
{
  "name": "Colección de fauna marina del Centro Oceanográfico de Canarias",
  "uri": "https://colecciones.gbif.es/ws/collection/co245",
  "uid": "co245"
},
{
  "name": "Instituto Español de Oceanografía. Centro Oceanográfico de Canarias",
  "uri": "https://colecciones.gbif.es/ws/institution/in105",
  "uid": "in105"
}
],
```

Also [this simple non-official util](https://gist.github.com/vjrj/c8edfc91145907e9e54f68009c4ec5d7) helps to check data mappings in the collectory.

(*) **Note**: If you use chrome, check [this extension](https://github.com/callumlocke/json-formatter) or similar to visualize well `json` pages. Firefox do this well out of the box.

## In case don't have collectionCode in your datasets

If some of your publishers do not include `collectionCode` in their datasets a solution is to include a default `collectionCode` using the "Default values for DwC fields". 

A capture of adding default `collectionCode` in data resource edition:

![default collectionCode](/AtlasOfLivingAustralia/documentation/wiki/img/defaultColCode.png)

## Missing mappings

You can search for collections or institutions without mappings:

```sql
SELECT c.id, c.acronym, c.name FROM collection c WHERE c.id NOT IN (SELECT pm.collection_id FROM provider_map pm);
SELECT i.id, i.acronym, i.name FROM institution i WHERE i.id NOT IN (SELECT pm.institution_id FROM provider_map pm);
```

Also you can search for drs without institution:

http://your-solr/solr/biocache/select?q=-institution_uid:[%22%22%20TO%20*]&rows=0&wt=json&facet.field=data_resource_uid&facet=on&facet.limit=-1&json.nl=map&facet.sort=index&facet.mincount=1

and without collection code:

http://your-solr/solr/biocache/select?q=-collection_uid:[%22%22%20TO%20*]&rows=0&wt=json&facet.field=data_resource_uid&facet=on&facet.limit=-1&json.nl=map&facet.sort=index&facet.mincount=1

The same in pipelines indexes:

http://your-solr/solr/biocache/select?q=-collectionUid:[%22%22%20TO%20*]&rows=0&wt=json&facet.field=dataResourceUid&facet=on&facet.limit=-1&json.nl=map&facet.sort=index&facet.mincount=1

and:

http://your-solr/solr/biocache/select?q=-institutionUid:[%22%22%20TO%20*]&rows=0&wt=json&facet.field=dataResourceUid&facet=on&facet.limit=-1&json.nl=map&facet.sort=index&facet.mincount=1