## Introduction

Swedish Biodiversity Data Infrastructure (SBDI) is a multi-container Docker application based on ALA modules deployed together as Docker services in a Docker swarm. Each of the ALA modules and their necessary backend components (database, search index, webserver, proxy) run in individual docker containers.

The portal is under active development and any customization made on individual ALA modules are available on their respective repositories  at:  
https://github.com/biodiversitydata-se

The ALA modules have been packaged and published as Docker images and are publicly available at:  
https://github.com/orgs/biodiversitydata-se/packages

Detailed documentation is available here:  
https://github.com/biodiversitydata-se/documentation-overview

## Applications in production

### ALA modules

| Application  | URL  |
| ------------- | ------------- |
| Biocache hub   | https://records.biodiversitydata.se |
| Biocache service   | https://records.biodiversitydata.se/ws |
| Collectory    | https://collections.biodiversitydata.se |
| Species/BIE     | https://species.biodiversitydata.se |
| Species/BIE service     | https://species.biodiversitydata.se/ws |
| Species lists     | https://lists.biodiversitydata.se |
| Image service  | https://images.biodiversitydata.se |
| Spatial hub | https://spatial.biodiversitydata.se |
| Spatial service | https://spatial.biodiversitydata.se/ws |
| Regions     | https://regions.biodiversitydata.se |
| Auth/CAS     | https://auth.biodiversitydata.se/cas |
| Userdetails     | https://auth.biodiversitydata.se/userdetails |
| Apikey     | https://auth.biodiversitydata.se/apikey |
| Dashboard     | https://dashboard.biodiversitydata.se |
| Logger     | https://logger.biodiversitydata.se |
| SDS     | https://sds.biodiversitydata.se |
| Sensitive     | https://sensitive.biodiversitydata.se |
| Namematching     | https://namematching.biodiversitydata.se |
| Data quality service     | https://data-quality-service.biodiversitydata.se/ |
| Biocollect     | https://biocollect.biodiversitydata.se |

### Other modules

| Application  | URL  |
| ------------- | ------------- |
| Web     | https://biodiversitydata.se |
| API docs     | https://api.biodiversitydata.se |
| ASV Portal     | https://asv-portal.biodiversitydata.se |
| Biologging     | https://biologging.biodiversitydata.se |
