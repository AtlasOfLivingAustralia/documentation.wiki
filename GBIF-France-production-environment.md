## Introduction

The data portal of the GBIF France can be found on the GBIF France site, section "Consulter/Accès au portail français du GBIF"

The 28th of May 2016, the GBIF France launched officially his data portal based on ALA. The main purpose for this portal is to provide data about the French data publishers with more precise tools than the GBIF.org. 3 sections are available: collections/dataset, occurence search and spatial portal. The spatial portal was launched on the 10th of June 2016. It the first one to be install by a developer outside the ALA Dev team.

The spatial portal official introduction can be found here : [Le portail national du GBIF France](http://formation.gbif.fr/main/document/showinframes.php?cidReq=10ANSDUGBIFFRANCE10JUIN2016&id_session=0&gidReq=0&gradebook=0&origin=&id=8) (French video)

The GBIF France put only one developer to configure and install the data portal and the spatial portal. But the rest of the GBIF France team was occasionnaly helping on the translation of the portal.

## Architecture

The portal is hosting  by the university of Lille, partner of France-Grilles (French node of [EGI network](www.egi.eu)).
The portal architecture is divided between several Virtual Machine (see diagram) to match the SOLR and Cassandra setup and requirements (who need their own VM) but also to separate modules. 

Since French is an UTF8 language, a certain amont of code modification is necessary to adapt the data portal to the French language specification. See the [GBIF France github](https://github.com/gbiffrance) for more informations about that.

## Diagram

This is current production environment of GBIF France for the occurrence research engine (generic-hub) and metadata portal (collectory) architecture. 

![GBIF France architecture](https://github.com/gbiffrance/documentation/blob/master/screenshot/GBIF_France_architecture.PNG)

Because of a incoming migration on our hosting new architecture, the VMs name will change but the global architecture will mostly remain the same.

## Mains local points to this portal

The portal will soon ingest Benin information:
- all Beninese data (datasets, data providers and institutions) will be insert in the French collectory;
- Modifications had been made to change the front according the page you visit. If you click on a Beninese data publisher, you will see GBIF Benin theme and in the same way, with a French data publisher and the GBIF French theme.

## Stats

Not available now