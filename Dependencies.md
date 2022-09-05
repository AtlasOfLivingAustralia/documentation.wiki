## TOC 

* [Introduction](#introduction)
* [Uses](#uses)
* [Syntax used](#syntax-used)
   * [Versions constraints syntax](#versions-constraints-syntax)
   * [Semantic versioning](#semantic-versioning)
* [Dependencies list](#dependencies-list)
   * [Other dependencies relevant only for the LA Community](#other-dependencies-relevant-only-for-the-la-community)
* [End](#end)

## Introduction 

This is a simple list of LA components, dependencies and version constraints.

This page specify version numbers and version constraints in a similar way that pub.dev and other [software packages](https://www.debian.org/doc/debian-policy/ch-relationships.html) do.

## Uses
 
This list can be used as documentation to give some recommendations during LA portal upgrades. 

But this information is also specially useful as a source for [software](https://github.com/living-atlases/la-toolkit/blob/master/lib/models/dependencies.dart#L65) or [packaging dependencies](https://github.com/gbif/pipelines/blob/a93ab74efaf742a002bb500e3cc5bebde862102d/livingatlas/debian/control#L17) specification. Some screenshots from the [la-toolkit](https://github.com/living-atlases/la-toolkit):

![](/AtlasOfLivingAustralia/documentation/wiki/img/la-toolkit-dependencies.png)

![](/AtlasOfLivingAustralia/documentation/wiki/img/la-toolkit-dependencies-sw-sel-big.png)

## Syntax used

The structure of this list is like this: 
- some-module-name (version constraint): dependency (version constraint), another-dependency (version constraint), ...
- some-module-name (other version constraint): dependency (other version constraint)

### Versions constraints syntax

- `any`: any version.
- `^` followed by a version string. Versions compatible with the version. Example: `^1.0.0` allows any version from `1.0.0` to `2.0.0` (but not including `2.0.0`).
- a series of version parts. Each part can be one of:
  - A version string like `1.2.3`.
  - A comparison operator (`<`, `>`, `<=`, or `>=`) followed by a version string.

Examples of versions:
- `any`
- `^0.7.2`
- `^1.0.0`
- `1.2.3-SNAPSHOT`
- `<= 5.1.4`
- `> 2.0.4 <= 2.4.6`

### Semantic versioning

Please try to use semantic versioning [[https://semver.org/]] in future LA releases. So these are valid versions:

- `1.0.0`
- `0.1.0-SNAPSHOT`

but these are invalid:

- `1.0` 
- `0.1-SNAPSHOT`
- `1.0.1.1` 

## Dependencies list

This is the alphabetical list of known recommended dependencies:

- ala-install (>= 2.0.3): ansible (2.10.3) [↗](https://github.com/AtlasOfLivingAustralia/ala-install/releases/tag/v2.0.3), ubuntu (>= 18.04)
- biocache-service (>= 2.5.0): tomcat (>= 9)
- biocache-service (>= 2.7.0): biocache-store (>= 2.6.1) [↗](https://github.com/AtlasOfLivingAustralia/biocache-service/releases/tag/2.7.0)
- biocache-store (any): biocache-service (< 3.0.0) 
- biocache-store (>= 2.4.5): image-service (>= 1.0.7) [↗](https://github.com/AtlasOfLivingAustralia/biocache-store/releases/tag/2.4.5)
- image-service (>= 1.1): ala-install (>= 2.0.8) [↗](https://github.com/AtlasOfLivingAustralia/ala-install/releases/tag/v2.0.8)
- pipelines (any): biocache-service (>= 3.0.0)
- pipelines (any): ala-install (>= 2.1.0) [↗](https://github.com/AtlasOfLivingAustralia/ala-install/releases/tag/v2.1.0)
- pipelines (any): ala-namematching-service (> 1.0.0) [↗](https://github.com/AtlasOfLivingAustralia/biocache-service/commit/b91602e9d914ceee3ea41ba7656dd1c73e95662a#commitcomment-57637779)
- pipelines (any) image-service (>= 1.1.7.4) [↗](https://github.com/AtlasOfLivingAustralia/image-service/releases/tag/1.1.0) 
- spatial-hub (>= 0.3.12): spatial-service (> 0.3.12) [↗](https://github.com/AtlasOfLivingAustralia/spatial-hub/releases/tag/0.3.12)
- spark (^2.4.5): java (^8)
- hadoop(^2.8.2): java (^8)
- pipelines (any): java (^8) [↗](https://github.com/gbif/pipelines/issues/611)
- solr (^8) + zookeeper: java (^11) both
- ala-namematching-service (with ala-name-matching >= 0.4.0): lucene 8 indexes
- ala-namematching-service (with ala-name-matching < 0.4.0): lucene 6 indexes
- ala-sensitive-data-service (< 1.4.7): lucene 6 indexes
- ala-sensitive-data-service (>= 1.4.7): lucene 8 indexes
- bie-index: nameindex (lucene 6 indexes)
- species-list (< 4.0): nameindex (lucene 6 indexes)
- species-list (>= 4.0): namematching-ws service (so lucene 8 indexes) [↗](https://github.com/AtlasOfLivingAustralia/specieslist-webapp/issues/199)
- sds: nameindex (lucene 6 indexes)
- ala-cas-5 (>= 6.5.6-3): cas-management (>= 6.5.5-2), userdetails (>= 3.0.1), apikey (>= 1.7.0), java (>= 11)
- cas-management (>= 6.5.5-2): ala-cas-5 (>= 6.5.6-3), userdetails (>= 3.0.1), apikey (>= 1.7.0), java (>= 11)
- userdetails (>= 3.0.1): ala-cas-5 (>= 6.5.6-3), cas-management (>= 6.5.5-2),  apikey (>= 1.7.0), java (>= 11)
- apikey (>= 1.7.0): ala-cas-5 (>= 6.5.6-3): cas-management (>= 6.5.5-2), userdetails (>= 3.0.1), java (>= 11)
- ala-bie-hub (> 2.0.1): java (>= 11), 
- alerts (>= 2.0.0): java (>= 11), 
- logger (> 4.0.1): java (>= 11),

### OS dependencies

**Note**: This part is a WIP section while we complete tests of [#598](https://github.com/AtlasOfLivingAustralia/ala-install/issues/598) and [#599](https://github.com/AtlasOfLivingAustralia/ala-install/issues/599).

- collectory: ubuntu (>= 18.04 <= 20.04)
- ala_hub: ubuntu (>= 18.04 <= 20.04)
- biocache_service: ubuntu (>= 18.04 <= 20.04)
- ala_bie: ubuntu (>= 18.04 <= 20.04)
- bie_index: ubuntu (>= 18.04 <= 20.04)
- images: ubuntu (>= 18.04 <= 20.04)
- species_lists: ubuntu (>= 18.04 <= 20.04)
- regions: ubuntu (>= 18.04 <= 20.04)
- logger: ubuntu (>= 18.04 <= 20.04)
- solr: ubuntu (>= 18.04 <= 20.04)
- solrcloud: ubuntu (>= 18.04 <= 20.04)
- zookeeper: ubuntu (>= 18.04 <= 20.04)
- cas (5.3.12-2): ubuntu (>= 18.04 <= 20.04)
- cas (6.5.6-1): ubuntu (20.04)
- userdetails: ubuntu (>= 18.04 < 20.04)
- cas_management: ubuntu (>= 18.04 <= 20.04)
- apikey: ubuntu (>= 18.04 <= 20.04)
- spatial: ubuntu (>= 18.04 < 20.04) postgresql postgis
- spatial_service: ubuntu (>= 18.04 <= 20.04)
- geoserver: ubuntu (>= 18.04 <= 20.04)
- webapi: ubuntu (>= 18.04 <= 20.04)
- dashboard: ubuntu (>= 18.04 <= 20.04)
- sds: ubuntu (>= 18.04 <= 20.04)
- alerts: ubuntu (>= 18.04 <= 20.04)
- doi: ubuntu (>= 18.04 <= 20.04)
- biocache_backend: ubuntu (>= 18.04 <= 20.04)
- biocache_cli: ubuntu (>= 18.04 <= 20.04)
- nameindexer: ubuntu (>= 18.04 <= 20.04)
- namematching_service: ubuntu (>= 18.04 <= 20.04)
- sensitive_data_service: ubuntu (>= 18.04 <= 20.04)
- data_quality: ubuntu (>= 18.04 <= 20.04)
- pipelines: ubuntu (>= 18.04 <= 20.04)
- spark: ubuntu (>= 18.04 <= 20.04)
- hadoop: ubuntu (>= 18.04 <= 20.04)
- pipelinesJenkins: ubuntu (>= 18.04 <= 20.04)
- biocollect: ubuntu (>= 18.04 <= 20.04)
- pdfgen: ubuntu (>= 18.04 <= 20.04)
- ecodata: ubuntu (>= 18.04 <= 20.04)
- ecodata_reportin: ubuntu (>= 18.04 <= 20.04)

- (...)

### Other dependencies relevant only for the LA Community

This is a list of dependencies only relevant for the LA Community for some reason (for instance, because the code is adapted to be used by the LA community outside Australia).

- alerts (>= 1.5.1): regions (>= 3.3.5), biocache-hub (>= 3.2.9), bie-hub (>= 1.5.0) [↗](https://github.com/AtlasOfLivingAustralia/alerts/issues/57)
- dashboard (>= 2.2): ala-install (>= 2.0.5) [↗](https://github.com/AtlasOfLivingAustralia/ala-install/releases/tag/v2.0.5)
- doi (>= 1.1): biocache-service (>= 2.5.0), regions (>= 3.3.4) [↗](https://github.com/AtlasOfLivingAustralia/doi-service/releases/tag/1.1)
- (...)

**Feel free to edit** and improve this page!
