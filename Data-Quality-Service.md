### Introduction

In this page we will provide you with detailed steps to install, configure and deploy this service.

### Installation

The Data Quality Service provided by the Atlas of Living Australia (ALA) can be deployed as an additional and optional service. To ensure proper installation and compatibility, follow these steps:

- Install compatible versions and profiles based on the backend you are using. The `la-toolkit` provides guidance on how to install compatible versions. For example, if you are still using `biocache-store`, you will need to install `data-quality < 1.3.0`, instead of a recent `data-quality` service.
- Deploy the service with `ansible`.
- Enable the service using the `la-toolkit`.
![Data Quality Enabled in the la-toolkit](/AtlasOfLivingAustralia/documentation/wiki/img/dq-toolkit.png)
- or by editing your inventories (adding `data_quality_enabled = true` to your inventories).

- Download the sample profiles and adapt them to your needs. For instance, you can translate or replace `LA` with your portal name:

  - [profile_la.json](dq/profile_la.json)
  - [profile_la_legacy.json](dq/profile_la_legacy.json)
  - [profile_csdm.json](dq/profile_csdm.json)
  - [profile_csdm_legacy.json](dq/profile_csdm_legacy.json) 
  - [profile_re_usable.json](dq/profile_re_usable.json)
  - [profile_re_usable_legacy.json](dq/profile_re_usable_legacy.json)

- Import your adapted profiles in your deployed data quality service admin interface:

![Import the profiles](/AtlasOfLivingAustralia/documentation/wiki/img/dq-import.png)

- Depending on the backend you are using, enable the legacy profiles or the pipelines profiles.
