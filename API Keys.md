> Everything You Always Wanted to Know About ALA API Keys But Were Afraid to Ask

* [Introduction](#introduction)
* [Creating API keys](#creating-api-keys)
* [Some API keys variables and usages](#some-api-keys-variables-and-usages)

## Introduction

As far we know there are three types of API keys in ALA:

- External API keys: That is Google Maps, trove, eol, maxmind, etc, keys
- Old ALA keys: Simple secrets strings configured in modules config/propierties used to authorize some update operations by other modules and trusted components
- New ALA keys: The same but generated and validated in the `apikey` service, that is `https://auth.l-a.site/apikey`

New API keys usage is a work in progress, you can see a good summary [in this issue](https://github.com/AtlasOfLivingAustralia/data-management/issues/407).

From my point of view apikey right now is a simple module that

One of the use of API keys is allow admins generate and config api keys in modules that later are used by these modules for some limited web service calls (for instance, those that can update our data).

These keys [can be verified externally via /ws/check](https://github.com/AtlasOfLivingAustralia/apikey/blob/9eee742d63d18b9a16b73c8f6cdea0eae971e307/grails-app/controllers/apikey/UrlMappings.groovy#L6).

As a sample:

- in BIE this is used [to allow a write call that updateImages (preferred one)](https://github.com/AtlasOfLivingAustralia/bie-index/blob/2d1c6581ef892b2ff74e6138e6c57027713161b6/src/main/resources/public/openapi.yml#L787)
but not for the rest of calls.
- in Specieslist is used [to allow create a new list via webservice](https://github.com/AtlasOfLivingAustralia/specieslist-webapp/blob/27b240eb76f56f1073366d3945c85cbc27ca5701/grails-app/controllers/au/org/ala/specieslist/WebServiceController.groovy#L328)
- Etcétera.

## Creating API keys

For creating API keys you should be authenticated in you CAS system:
- `https://auth.l-a.site/cas/login`
and have a `ROLE_ADMIN`. See [[Roles|User-Roles-and-Services]] for more info. Then you will able to create keys in your:
- `https://auth.l-a.site/apikey`

## Some API keys variables and usages

TODO
