More that the level of internationalization of each LA module code, this is a list of known enhancement and bug issues related with i18n in LA software: 

* For now, spatial only works well with `ISO-8859-1` layers. See [this thread](https://github.com/AtlasOfLivingAustralia/spatial-service/issues/142#issuecomment-571796518) for a summary of next development steps.
* There are some `UTF-8` encoding issues in mysql databases (in CAS and specieslists). For new developments this should be fixed thanks to this [PR](https://github.com/AtlasOfLivingAustralia/ala-install/pull/362), but if you deployed your mysql DBs previously to this PR you can be affected.
* ~There are several tasks to improve the internationalization of ALA. For instance the use of the [ala-i18n debian package](https://github.com/living-atlases/ala-i18n) and  this [related PRs](https://github.com/search?q=is%3Apr+author%3Avjrj+org%3AAtlasOfLivingAustralia+ala-i18n&type=Issues). 
As soon as these PRs are merged, released and deployed the internationalization of ALA to new languages or of ALA will be quite straightforward and automatized.~
* It seems that [all properties should be in ISO-8859-1](https://stackoverflow.com/questions/4659929/how-to-use-utf-8-in-resource-properties-with-resourcebundle/4660058#4660058) with [java < 9](https://stackoverflow.com/a/34268213/642847). This affects to i18n properties but also to properties configs. So `/data/*/config/*properties` should be `iso-8859-1` if, for instance, your Organization Name has non latin characters. See [this PR](https://github.com/AtlasOfLivingAustralia/ala-install/pull/382).

Many of these i18n functionalities are not necessary per se for ALA node so PRs and translations from other countries with these necessities are welcome.

## Additional issues

* https://github.com/AtlasOfLivingAustralia/collectory-plugin/labels/i18n
* biocache-hub: `map.spatialportal.btn.title = Continue analysis in ALA Spatial Portal`

## More info
Read more about [[LA internationalization|ALA-Internationalization-(i18n)]].