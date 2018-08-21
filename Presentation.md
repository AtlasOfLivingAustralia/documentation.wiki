## Data Hub

A Data Hub is a front end to ALA, its main goal is to show a subset of the data.

The subset of data can be split by region, taxonomy, basisofrecord (specimen only), temporal lapse or by any query.

A display of a subset is a Hub. Hubs can be regional, taxonomic and thematic (depending on how the data is split)

One portal can have a lot of Hubs, each of them focused on different data and environnements: one can be about the data inside a specific region, another can show the data about a species in the 20s, ....

Hubs can have differents active modules inside them, each of them are independant from the others (at least on the front-end)

## Biocache and BIE

Biocache and BIE (species pages) are used as query context; they can be configured in externals configuration files:

     Biocache : /data/ala-hub/config/ala-hub-config.properties

     BIE : /data/ala-bie/config/ala-bie-config.properties

Demo queries in the biocache can be made with "dq="
    
BIE load Darwin Core Archive (DwCA) and can be extensible, support for adhoc fields and for the "Distribution" extension exist.
    
Example of a query on BIE : "fq=distribution:Scotland"


## Hub Examples:

* [[Australia|https://collections.ala.org.au/dataHub/list]]

* UK : 4 regional portals ([[NBN Atlas|https://nbnatlas.org/]], [[NBN Atlas Northern Ireland|https://isleofman.nbnatlas.org/]], [[NBN Atlas Scotland|https://scotland.nbnatlas.org/]] and [[NBN Atlas Wales|https://wales.nbnatlas.org/) and more to come
 

***

For more technical information, see section 2.6 Data Hub on the [[ALA Key Technical Documentation (English) |https://www.gbif.org/document/82847/ala-key-technical-documentation-english]]
