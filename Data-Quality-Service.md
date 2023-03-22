## Data Quality Service installation and extra steps

### Installation

The Data Quality Service provided by ALA can be deployed as an additional and optional service. 


- Be careful and install compatible versions and profiles depending on the backend you are using. The `la-toolkit` should give you some advices about how to install compatible versions. For instance, you'll need biocache-service <= 2.6.1 if you still use biocache-store and a not recent data-quality service (a compatible version with java 8 will be ok in this case.
- Deployed it with ansible
- Enable the service, for instance, via the toolkit 

![Data Quality Enabled in the la-toolkit](/AtlasOfLivingAustralia/documentation/wiki/img/dq-toolkit.png)

or editing your inventories (adding `data_quality_enabled = true` to your inventories).

- Download these sample profiles and edit them for you needs (you can translate our use your portal name instead of `LA`.)

  - [profile_csdm.json](profile_csdm.json)
  - [profile_csdm_legacy.json](profile_csdm_legacy.json)
  - [profile_la.json](profile_la.json)
  - [profile_la_legacy.json](profile_la_legacy.json)
  - [profile_re_usable.json](profile_re_usable.json)
  - [profile_re_usable_legacy.json](profile_re_usable_legacy.json)

- Import your adapted profiles in your deployed data quality admin interface:

![Import the profiles](dq-import.png)

