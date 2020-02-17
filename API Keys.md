> Everything You Always Wanted to Know About ALA API Keys But Were Afraid to Ask

* [Introduction](#introduction)
* [Creating API keys](#creating-api-keys)
* [Some API keys variables and usages](#some-api-keys-variables-and-usages)

## Introduction

As far we know there are three types of API keys in ALA:

- External API keys: That is Google Maps, trove, bhl, maxmind, flickr, etc, keys
- Old ALA keys: Simple secrets strings configured in modules config/propierties used to authorize some update operations by other modules and trusted components
- New ALA keys: The same but generated and validated in the `apikey` service, that is `https://auth.l-a.site/apikey`

New API keys usage is a work in progress, you can see a good summary [in this issue](https://github.com/AtlasOfLivingAustralia/data-management/issues/407).

One of the use of API keys is allow admins generate and configurate API Keys in modules that later can used by these modules or apps for some web service calls (for instance, those that can update our data).

These keys [are verified externally via /ws/check](https://github.com/AtlasOfLivingAustralia/apikey/blob/9eee742d63d18b9a16b73c8f6cdea0eae971e307/grails-app/controllers/apikey/UrlMappings.groovy#L6).

As a sample:

- in BIE this is used [to allow a write call that updateImages (preferred ones)](https://github.com/AtlasOfLivingAustralia/bie-index/blob/2d1c6581ef892b2ff74e6138e6c57027713161b6/src/main/resources/public/openapi.yml#L787)
but not for the rest of calls.
- in Specieslist is used [to allow create a new list via webservice](https://github.com/AtlasOfLivingAustralia/specieslist-webapp/blob/27b240eb76f56f1073366d3945c85cbc27ca5701/grails-app/controllers/au/org/ala/specieslist/WebServiceController.groovy#L328).
- in Biocache [many operations](https://github.com/AtlasOfLivingAustralia/biocache-service/search?q=shouldPerformOperation&unscoped_q=shouldPerformOperation) are performed if there are requested by a correct user or a correct API Key.
- Etcétera.

## Creating API keys

### Non ALA keys

You should request and configure (via, for instance, your ansible inventories) some API Keys from external services in order to ALA modules work properly:

- Google Map API Key (used by several services like Biocache or Spatial): https://developers.google.com/maps/documentation/javascript/get-api-key
- Trove API Key (used by species): https://help.nla.gov.au/trove/building-with-trove/api
- BHL API key (used also by species): https://www.biodiversitylibrary.org/getapikey.aspx
- Maxmind (the company providing the geoip database): https://dev.maxmind.com/geoip/geoipupdate/

If you want to use external authentication via CAS (like Google, Github, Facebook, etc authentication):
- https://apereo.github.io/cas/5.1.x/installation/OAuth-OpenId-Authentication.html

Configure in your inventories these keys setting:

- `google_api_key` and `google_apikey`
- `trove_api_key`
- `bhl_api_key`
- `maxmind_account_id` and `maxmind_license_key`

### ALA new keys

For creating API keys you should be authenticated in you CAS system via `https://auth.l-a.site/cas/login` and have a `ROLE_ADMIN`. See [[Roles|User-Roles-and-Services]] for more info. Then you will able to create keys in your `https://auth.l-a.site/apikey`.


## Some API keys variables and usages

### Configurable API Keys


| Module  | config variable  | ansible variable  | Description  |
|:-:|:-:|:-:|:-:|
| collectory | `security.apikey.checkEnabled` | `api_key_check_enabled`| If enabled `true` Collectory Webservices authenticate `POST`, `PUT` and `DELETE` calls via valid new api keys. The IPT of data providers can be scanned also via a scan call authenticated with an API Key. |
| collectory | `gbifEndorsingNodeKey` | `gbif_endorsing_node_key` | |
| collectory | `gbifInstallationKey`|`gbif_installation_key`| |
| collectory | `api_key` | `api_key` |[code](https://github.com/AtlasOfLivingAustralia/ala-install/blob/7f59713fa40f5fcfb3af0969b97ebc8a75ea0913/ansible/roles/collectory/templates/config/collectory-config.properties#L36) |
| biocache-hub | `biocache.apiKey`|` biocache_api_key` | Used to perform some update operations over `biocache-service`, like `addAssertion`, `deleteAssertion`, `getRecords`.|
| biocache-hub | `bieApiKey` | `bie_index_api_key` | It seems that is used by Preferred Species (TODO: recheck this in the code).|


#### Others

_Work in progress_

- ```
  ansible/roles/biocache-properties/templates/biocache-config.properties:
  imageservice.api.key={{ image_service_apiKey | default('Define images API key in inventory file') }}
```

(...)

- ```
  ansible/roles/biocache-properties/templates/biocache-config.properties:
  registry.api.key={{ registry_api_key | default('') }}
```

(...)

- ```
  ansible/roles/biocache-properties/templates/biocache-config.properties:
  doi.service.apiKey={{ doi_service_apiKey | default('Define API key in inventory file') }}
```

(...)


(...)

- ```
  ansible/roles/bie-hub/defaults/main.yml:
  bie_index_api_key:

```

(...)

- ```
  ansible/roles/bie-hub/templates/bie-hub-config.properties:
  bieService.apiKey={{ bie_index_api_key }}
```

(...)

- ```
  ansible/roles/bie-hub/templates/bie-hub-config.properties:
  speciesList.apiKey={{ speciesList_api_key }}
```

(...)

- ```
  ansible/roles/bie-index/templates/bie-index-config.yml:
    apikey:
```

(...)

- ```
ansible/roles/spatial-hub/templates/spatial-hub-config.yml:
api_key:
 {{ spatial_service_api_key  | default('') }}
```

(...)

- ```
  ansible/roles/spatial-service/templates/spatial-service-config.yml:
  serviceKey: {{ spatial_service_service_key  | default('') }}
```

(...)

- ```
  ansible/roles/spatial-service/templates/spatial-service-config.yml:
  slaveKey: "{{ spatial_service_slave_key | default('') }}"
```

(...)

- ```
  ansible/roles/spatial-service/templates/spatial-service-config.yml:
  serviceKey: "{{ spatial_service_service_key | default('') }}"
```

(...)

- ```
  ansible/roles/spatial-service/templates/spatial-service-config.yml:
  api_key: {{ spatial_service_api_key  | default('') }}
```

(...)
