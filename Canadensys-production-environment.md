## Presentation

### Introduction
Since october 2017, Canadensys run its portal in production. \
The portal is offering these user modules:
- biocache-hub : http://explorer.canadensys.net
- collectory   : http://collections.canadensys.net
- images       : http://images.canadensys.net

The portal is offering these api modules:
- ws-biocache-hub : http://explorer-ws.canadensys.net
- ws-collectory : http://collections.canadensys.net/ws


### Metadata on the portal development (number of developers and time allowed to the portal for instance)

The portal has been developped by 1 programmer. \
The production portal was opened faster thanks to a [CESP coordination between GBIF France and Canadensys](https://www.gbif.org/project/83349/francophone-mentoring-and-translation-of-the-open-source-ala-platform).

### informations about :
#### the structure that host the portal :
- biocache-hub : ala-hub (v.1.8.7) and biocache-hub (v.0.75)
- collectory   : ala-collectory (v.1.4.0SnapShot) and collectory (v.1.8)
- images       : image-service (v.0.8)

#### the portal architecture
The portal is based on 8 VM with ubuntu 16.06. More information on the diagram part.

#### other informations (who, what, how, when and where)
Servers are hosted in the Center Of Biodiversity (IRBV-UDM) \
Server capacity : 48 VCPU,  128 Go \
Number of VM: 8

### Stats

01/01/2018:
- 25 institutions
- 49 collections
- 68 datasets
- 4 218 828 occurrences

Targeted (in two years):
- 30 000 000 occurrences (citizen science included)

## Diagram

![Canadensys ALA Diagram](https://www.dropbox.com/s/gefunrgkjssufme/canadensys_ala_wikipage.png?dl=1)

[Canadensys ALA Diagram (75%)](https://www.dropbox.com/s/xzjrqq0oqi6upjd/canadensys_ala_75.png?dl=1) \
[Canadensys ALA Diagram (50%)](https://www.dropbox.com/s/udvojswhjmffv1m/canadensys_ala_50.png?dl=1)

## Mains local points to this portal

We have some modifications [for the collectory](https://github.com/Canadensys/canadensys-collectory/tree/master/grails-app/views) and [in the layout](https://github.com/Canadensys/canadensys-layout)

