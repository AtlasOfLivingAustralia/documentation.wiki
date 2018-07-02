## Introduction
The [Atlas of Living Costa Rica](http://www.crbio.cr/) was launched in 2006 aiming at providing integrated, free, and open access to data and information about the Costa Rican biodiversity in order to support science, education, and biodiversity conservation. In 2016, it was rebuild with software components developed by the [Atlas of Living Australia (ALA)](https://www.ala.org.au/). The Atlas is managed by the **Biodiversity Informatics Research Center (CRBio)** and the **National Biodiversity Institute (INBio)**.

Nowadays, the Atlas of Living Costa Rica includes nearly eight million georeferenced species occurrence records, mediated by the [Global Biodiversity Information Facility (GBIF)](https://www.gbif.org/), which come from more than 900 databases and have been published by research centers in 36 countries. Half of those records are published by Costa Rican institutions. In addition, CRBio is making a special effort to enrich and share more than 5000 species pages, developed by INBio, about Costa Rican vertebrates, arthropods, molluscs, nematodes, plants and fungi.

Four developers are currently working on the portal. The source code is available at the [GitHub repository of the Atlas of Living Costa Rica](https://github.com/AtlasBiodiversidadCostaRica).

## Architecture
The Atlas of Living Costa Rica is implementing the following ALA modules:

**Biocache**: for searching occurrence records.

**Collectory**: for managing metadata about institutions and their datasets.

Besides, the portal includes the following homemade modules:

**_Atta_ biodiversity information system**: it has been developed by INBio to manage the Costa Rican biodiversity information that the institution generates. The system includes a module for species pages publication that is also in use in the Atlas of Living Costa Rica.

**Communication portal**: implemented in the WordPress content management system. Works also as an entry point to the whole system.


Work is in progress regarding the implementation of the Biodiversity Information Explorer (BIE) for managing species pages.

## Diagram
![Architecture diagram](https://github.com/AtlasBiodiversidadCostaRica/assets/blob/master/architecture-diagram.jpg)