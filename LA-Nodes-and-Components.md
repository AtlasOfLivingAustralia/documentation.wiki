*Draft*

## Intro

This page is a matrix of LA main components running in each LA node.

This can be useful for:
- just informational purposes,
- testing when trying to help other nodes,
- collect data stats,
- and finally, auto-generate an equivalent matrix with up-to-date [LA nodes current component versions](https://github.com/AtlasOfLivingAustralia/documentation/wiki/Components-versioning) (thanks to the [Grails Build Info plugin](https://grails.org/plugin/build-info) and meta tags).

Please, add & update your node components (try to use an alphabetical order):

## Nodes and Components

<!--tstart-->
| Node Name                                       | Collectory                           | Biocache                              | Biocache Service                           | Species                       | Species Service                  | Species Lists                 | Regions                         | Images                          | Spatial                                    | CAS                           | Sightings                          | Alerts                         | Volunteer                         | Logger | Sandbox | Dashboard | UserDetails | Biocollect | *Add components here* |
| -                                               | -                                    | -                                     | -                                          | -                             | -                                | -                             | -                               | -                               | -                                          | -                             | -                                  | -                              | -                                 | -                   | -                   | -                   | -                   | -                   || -                   |
| [Atlas of Living Australia](https://ala.org.au) | [✓](https://collections.ala.org.au)  | [✓](https://biocache.ala.org.au)      | [✓](https://biocache.ala.org.au/ws)        | [✓](https://bie.ala.org.au)   | [✓](https://bie.ala.org.au/ws)   | [✓](https://lists.ala.org.au) | [✓](https://regions.ala.org.au) | [✓](https://images.ala.org.au)  | [✓](https://spatial.ala.org.au)            | [✓](https://auth.ala.org.au/cas/)  | [✓](https://sightings.ala.org.au/) | [✓](https://alerts.ala.org.au) | [✓](https://volunteer.ala.org.au)| [✓](https://logger.ala.org.au) | [✓](https://sandbox.ala.org.au) | [✓](https://dashboard.ala.org.au)  | [✓](https://auth.ala.org.au/userdetails) | [✓](https://www.ala.org.au/biocollect/) |        |
| [Atlas of Living Costa Rica](http://www.crbio.cr/) | [✓](http://datos.crbio.cr/collectory/) | [✓](http://datos.crbio.cr/generic-hub/) | [✓](http://datos.crbio.cr/biocache-service) |
| [BioAtlas Sweden](https://bioatlas.se/)         | [✓](https://bioatlas.se/collectory/) | [✓](https://bioatlas.se/generic-hub/) | [✓](https://bioatlas.se/biocache-service/) |                               |                                  |                               |                                 | [✓](https://bioatlas.se/images) |                                            | [✓](https://auth.bioatlas.se/cas/) |                                    |                                |                                   |                     |
| [Canadensys](http://canadensys.net)             | [✓](http://collections.canadensys.net) | [✓](http://explorer.canadensys.net) | [✓](http://explorer-ws.canadensys.net) |  |  |  |  | [✓](http://images.canadensys.net) | | [✓](http://auth.canadensys.net) | | [✓](http://data.canadensys.net/alerts) | | [✓](http://logger.canadensys.net/) | | [✓](https://dashboard.canadensys.net)  | [✓](https://auth.canadensys.net/userdetails) |
| [Elurikkus - Estonia](https://elurikkus.ee/en)  | [✓](https://elurikkus.ee/collectory/) | [✓](https://elurikkus.ee/generic-hub/) | [✓](https://elurikkus.ee/biocache-service/) | [✓](https://elurikkus.ee/bie-hub/) | [✓](https://elurikkus.ee/bie-index/) | [✓](https://elurikkus.ee/lists/) | [✓](https://elurikkus.ee/regions/) |
| [GBIF Argentina](http://datos.sndb.mincyt.gob.ar/) | [✓](http://datos.sndb.mincyt.gob.ar/collectory/) | [✓](http://datos.sndb.mincyt.gob.ar/ala-hub/) | [✓](http://datos.sndb.mincyt.gob.ar/biocache-service) |  |  |  |  | [✓](http://datos.sndb.mincyt.gob.ar/ala-images) |
| [GBIF France](http://portail.gbif.fr/) | [✓](http://metadonnees.gbif.fr/) | [✓](http://recherche.gbif.fr/) | [✓](http://recherche-ws.gbif.fr) |  |  |  |  |  | [✓](http://spatial.gbif.fr/) |
| [GBIF Portugal](http://dados.gbif.pt/) | [✓](http://metadados.gbif.pt/collectory/) | [✓](http://dados.gbif.pt/generic-hub) |
| [GBIF Spain](https://gbif.es)                   | [✓](https://colecciones.gbif.es)     | [✓](https://registros.gbif.es)        | [✓](https://registros-ws.gbif.es)          | [✓](https://especies.gbif.es) | [✓](https://especies-ws.gbif.es) | [✓](https://listas.gbif.es)   | [✓](https://regiones.gbif.es)   | [✓](https://imagenes.gbif.es)   | [~](https://geo-ws.gbif.es/layers-service) | [✓](https://auth.gbif.es/cas/)     | | | | [✓](https://logger.gbif.es) | | |  [✓](https://auth.gbif.es/userdetails/) | 
| [NBN Atlas](https://nbnatlas.org/) | [✓](https://registry.nbnatlas.org/) | [✓](https://records.nbnatlas.org/) | [✓](https://records-ws.nbnatlas.org/) | [✓](https://species.nbnatlas.org/) | [✓](https://species-ws.nbnatlas.org/) | [✓](https://lists.nbnatlas.org) | [✓](https://regions.nbnatlas.org/) | [✓](https://images.nbnatlas.org/) | [✓](https://spatial.nbnatlas.org/) | [✓](https://auth.nbnatlas.org/cas/) |  | [✓](https://alerts.nbnatlas.org/) | | [✓](https://logger.nbnatlas.org/)| | | [✓](https://auth.nbnatlas.org/userdetails/) |
| [SNIBgt - Sistema Nacional de Información sobre Diversidad Biológica de Guatemala](http://snidbgtbio.conap.gob.gt/) | [✓](http://snidbgtbio.conap.gob.gt/collectory/) | [✓](http://snidbgtbio.conap.gob.gt/ala-hub/) | [✓](http://snidbgtbio.conap.gob.gt/biocache-service/) |  |  | [✓](http://snidbgtbio.conap.gob.gt/specieslists/) | | [✓](http://snidbgtbio.conap.gob.gt/images/) |
| *Add your node here* |                                                                                        
<!--tends-->

Symbol **~** means "Work in progress".

## Suggestions to update this table

- Copy the ALA row and paste in your preferred editor
- Edit with your node components
- Copy/paste again here
- Please *Preview* if this table renders correctly prior to save this page
- Please try to maintain the same concise format so later an utility can generate a matrix of component versions
- you can use [this script](https://gist.github.com/vjrj/772c5149d1e07d91041b260851401ef3) to generate a row just typing your node urls in order

## Related

* [LA nodes current component versions](https://github.com/AtlasOfLivingAustralia/documentation/wiki/Components-versioning)

## Use these services urls

You can get this table in raw format with:

```
curl -s -o - https://raw.githubusercontent.com/wiki/AtlasOfLivingAustralia/documentation/LA-Nodes-and-Components.md | egrep -v "Add your node|Node Name|\| -|^$" | awk '/tstart/{flag=1;next}/tends/{flag=0}flag'
```
please link here your derivative works (stats, graphs, etc).
