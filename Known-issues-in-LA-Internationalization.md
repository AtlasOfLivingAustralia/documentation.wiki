More that the level of internationalization of each LA module code, this is a list of known enhancement and bug issues related with `i18n` in LA software. After the Madrid 2025 workshop, we are trying to organize the `i18n` issues using parent `i18n` issues on each repository to track progress and to try to not duplicate efforts. 

Here is a list of parent issues:

- https://github.com/AtlasOfLivingAustralia/ala-bie-hub/issues/144
- https://github.com/AtlasOfLivingAustralia/ala-cas-5/issues/60
- https://github.com/AtlasOfLivingAustralia/alerts/issues/431
- https://github.com/AtlasOfLivingAustralia/bie-plugin/issues/266
- https://github.com/AtlasOfLivingAustralia/biocache-hubs/issues/638
- https://github.com/AtlasOfLivingAustralia/biocollect/issues/1700
- https://github.com/AtlasOfLivingAustralia/collectory/issues/265
- https://github.com/AtlasOfLivingAustralia/dashboard/issues/138
- https://github.com/AtlasOfLivingAustralia/doi-service/issues/101
- https://github.com/AtlasOfLivingAustralia/image-service/issues/230
- https://github.com/AtlasOfLivingAustralia/regions/issues/110
- https://github.com/AtlasOfLivingAustralia/spatial-hub/issues/494
- https://github.com/AtlasOfLivingAustralia/species-lists/issues/351
- https://github.com/AtlasOfLivingAustralia/specieslist-webapp/issues/329
- https://github.com/AtlasOfLivingAustralia/userdetails/issues/223
 
Or in a link: https://github.com/search?q=org%3AAtlasOfLivingAustralia+i18n%3A+Parent+issue+for+all+translation+tasks&type=issues

## Old i18n issues tracking.

* It seems that right-to-left languages are not [supported right now](https://collections.ala.org.au/?lang=he_IL), so LA needs some basic patching to [support it](https://stackoverflow.com/questions/45609733/grails-i18n-not-working-for-locale-he-hebrew).
* For now, spatial only works well with `ISO-8859-1` layers. See [this thread](https://github.com/AtlasOfLivingAustralia/spatial-service/issues/142#issuecomment-571796518) for a summary of next development steps.
* There are some `UTF-8` encoding issues in mysql databases (in CAS and specieslists). For new developments this should be fixed thanks to this [PR](https://github.com/AtlasOfLivingAustralia/ala-install/pull/362), but if you deployed your mysql DBs previously to this PR you can be affected.
* ~There are several tasks to improve the internationalization of ALA. For instance the use of the [ala-i18n debian package](https://github.com/living-atlases/ala-i18n) and  this [related PRs](https://github.com/search?q=is%3Apr+author%3Avjrj+org%3AAtlasOfLivingAustralia+ala-i18n&type=Issues). 
As soon as these PRs are merged, released and deployed the internationalization of ALA to new languages or of ALA will be quite straightforward and automatized.~
* ~It seems that [all properties should be in ISO-8859-1](https://stackoverflow.com/questions/4659929/how-to-use-utf-8-in-resource-properties-with-resourcebundle/4660058#4660058) with [java < 9](https://stackoverflow.com/a/34268213/642847). This affects to i18n properties but also to properties configs. So `/data/*/config/*properties` should be `iso-8859-1` if, for instance, your Organization Name has non latin characters. See [this PR](https://github.com/AtlasOfLivingAustralia/ala-install/pull/382).~

Many of these i18n functionalities are not necessary per se for ALA node so PRs and translations from other countries with these necessities are welcome.

## Current userdetails issues

- [ ] The heading introducing the forgotten password link (https://auth.gbif.es/userdetails/registration/forgottenPassword) is translated in Crowdin but still shown in English in that page: 

![image](https://user-images.githubusercontent.com/99327523/191919213-05510a23-9ed9-465d-adaa-b3d59d22333a.png)

- [ ] When creating a new account in https://auth.gbif.es/userdetails/registration/createAccount?lang=es, many warning messages can be shown. They are not present in Crowdin so they can't be translated: 

![image](https://user-images.githubusercontent.com/99327523/191920482-c7210251-b39a-4fd2-a93c-6df26fb7b9a6.png)

- [ ] On of the texts informing that the login has been succesful in https://auth.gbif.es/cas/login?locale=es&lang=es is translated in Crowdin but shown in English: 

![image](https://user-images.githubusercontent.com/99327523/191921705-ae1da70e-f743-4cc5-b9f7-e798076b4cd5.png)


## Current collectory i18n issues

- [ ] The sentence related to the number of registers for each group shown in the left side of the main page, is not present in Crowdin. Traslations should be as follows:
- 89 colecciones/bases de datos de fauna
- 21 colecciones/bases de datos de insectos
- 78 colecciones/bases de datos de plantas
- 4 colecciones/bases de datos de hongos

- E.g.

![image](https://user-images.githubusercontent.com/99327523/190325763-d55622dc-fb3d-4c10-994d-568036454cdd.png)





- [ ] When there is no data to display in the sections included in "Registros" tab "No data to display" is shown. It should be written in Spanish ("Sin datos que mostrar"). I can't find it in Crowdin.
![image](https://user-images.githubusercontent.com/99327523/185906153-bba0426b-1a2b-473b-ab7c-de67b7c91723.png)



- [ ] In the section "Por información de datos" in the tab "Registros", the word "assertions" is not translated as (aserciones). This word is shown when the arrow of the mouse is one any bar of the bar graph.
![image](https://user-images.githubusercontent.com/99327523/185904376-74cc8524-3333-4436-9579-731aee63d02e.png)



- [ ] There is not map legend/key explaning the meaning of the colours and shape of locations.
![image](https://user-images.githubusercontent.com/99327523/185875760-ff424cf2-6543-4bda-8076-02e89de44633.png)
It could be useful to add a text clarifiying that the numbers on the circles correspond to number of instituions and not number of collections.



- [ ] If there is not collection corresponding to one of the categories shown in the left buttons, the text "Haga clic en el nombre de la colección para ver más detalles, incluyendo los registros de especímenes digitalizados para la colección. Las colecciones no mostradas en el mapa (debido a la falta de información de ubicación) están marcadas" should not be present in the heading of "Lista" tab.
e.g.: Microorganismos
![image](https://user-images.githubusercontent.com/99327523/185873800-c5779615-5985-4334-bcd9-68b9880c831b.png)


- [ ] In a specific collection, in the tab that shows the registers digitalized available ("Registros") in the section "Por información de datos" (https://colecciones.gbif.es/public/show/co76?lang=es), "Not supplied" should be translated as "No facilitado / Sin datos". 
![image](https://user-images.githubusercontent.com/99327523/185870540-c18f2022-1186-4c57-9390-30dff66c1b8e.png)


- [ ] A message is shown in English about the number of collections when clicking on an institution pin on the map at Collectory main page (https://colecciones.gbif.es/?lang=es). It is desirable to get it in Spanish: "Tiene xxx colecciones/bases de datos". 
![image](https://user-images.githubusercontent.com/99327523/185866105-dd71d3fc-e68f-4921-a6e7-2a87781f4cd2.png)


- [ ] The sentence "Mostrar todo 111 colecciones" in the button "Todas las colecciones" in Collectory main page (https://colecciones.gbif.es/?lang=es) should be translated as "Mostrar 111 colecciones/bases de datos". It is not present in Crowdin.
![image](https://user-images.githubusercontent.com/99327523/185095227-9aaf52d6-a253-414e-8dac-79f35d7babda.png)

- [ ] Unclassified should be translated as "Sin clasificar" in "Estadísticas de uso" tab. I can't find it in Crowdin. 
![image](https://user-images.githubusercontent.com/99327523/185072266-5c421e3b-1c5f-4e58-a753-e658f86d4de5.png)


- [ ] Testing should be translated as "pruebas" in "Estadísticas de uso" tab. It is already translated in Crowdin: https://crowdin.com/translate/ala-i18n/310/en-es?filter=basic&value=0#q=Testing
![image](https://user-images.githubusercontent.com/99327523/185071585-75ab7974-7606-4252-ae66-c6f80c1687c4.png)


- [ ] Conservation management/planning should be translated as "gestión de conservación/planificación" in "Estadísticas de uso" tab. It is already translated in Crowdin: https://crowdin.com/translate/ala-i18n/310/en-es?filter=basic&value=0#q=Conservation%20management/planning
![image](https://user-images.githubusercontent.com/99327523/185070925-729731fc-b814-43e1-9deb-a57feac49af1.png)


- [ ] Dowloads should be translated as "descargas" in https://colecciones.gbif.es/public/show/co82?lang=es, in"Estadísticas de uso" tab.
![image](https://user-images.githubusercontent.com/99327523/185068525-9fd1b216-0702-493f-b6ce-71989539b562.png)


- [ ] sentence should use {0} for numbers so the translation can use the number in other position than English (code in `map.js`).
![image](https://user-images.githubusercontent.com/180085/183630114-2cb2dc4b-c372-4c91-8ac0-30bdd0fe010d.png)


- [ ] The message `of the collection` in collectory i18n messages, as Wouter Koch mentions in crowdin: "Combining partial sentences like this one is not going to generate grammatically correct sentences in all languages...". We should refactor [this code](https://github.com/AtlasOfLivingAustralia/collectory/blob/ea44f6217cbf94df6f052daf2eec37efdc309bae/grails-app/views/public/showCollection.gsp#L119), adding `{0}` args.
- [ ] ![image](https://user-images.githubusercontent.com/180085/166661691-b49ac1dd-12d6-4d18-9a2a-9e135236b176.png)
- [ ] Wrong sentence with number argument (at least in Spanish). Code: `public.map3.link.showall`.
![image](https://user-images.githubusercontent.com/180085/167403625-4a86f686-7755-43d7-9d07-cc091db70a67.png)


## Current ala-hub / biocache / records i18n issues

- [ ] ![image](https://user-images.githubusercontent.com/180085/161717274-7e8e9648-3970-44dc-9dd1-60f3a187f927.png)
[url](https://registros.gbif.es/occurrences/search?q=taxa%3A%22ilex%22&lang=es&disableQualityFilter=occurrence-status&fq=-occurrence_status%3Aabsent&disableQualityFilter=dates-post-1700&fq=-year%3A%5B*+TO+1700%5D#tab_mapView) 

## Current bie-index issues

- [ ] ![image](https://user-images.githubusercontent.com/180085/161718195-814b1e27-67cb-40ad-99f2-dfecdd83be62.png)
[source](
https://github.com/AtlasOfLivingAustralia/bie-index/blob/e9e6685c6902ee3f4cf5f3b1a2aee87edd691e64/grails-app/services/au/org/ala/bie/SearchService.groovy#L129)

## Current bie-hub / ala-bie-hub issues

- [ ] ![image](https://user-images.githubusercontent.com/180085/166232702-3d8bf3f0-fa3d-463d-b548-255a2d958183.png)
[source](https://github.com/AtlasOfLivingAustralia/ala-bie-hub/blob/c658f4758fd630b5e80cd6b0c988d14016d93803/grails-app/views/species/search.gsp#L24)
- [ ] Customization and i18n of https://listas.gbif.es/iconic-species

## Current spatial-hub / spatial-service issues


- [ ] The drop-down list shown for "Facet" (left side menu) has not translated terms. Some of them are arranged vertically.

![image](https://user-images.githubusercontent.com/99327523/190130445-70db52cd-b50a-43c8-ba63-93f2c79953a0.png)


- [ ] There are many forms which have many terms and sentences not translated into Spanish that are not present in Crowdin. E.g.

![image](https://user-images.githubusercontent.com/99327523/190131731-77d1d045-b186-4c2b-be42-57dda97e769a.png)


- [ ] There are sentences and words that are translated from English to Spanish in Crowdin, but remain not translated in forms. E.g.

![image](https://user-images.githubusercontent.com/99327523/190135602-32c3ad2c-47da-4da8-b5f5-6315391461dd.png)

## Data portal issues

- [ ] In the page showing the occurrence records from a specific institution, the word institution should be translated as "Institución"

E. g. https://registros.gbif.es/occurrence/search?q=institution_uid%3Ain119&lang=es

## ALA or Australia occurrences in messages

- alerts: `more.blogsnews.update.message=New ALA blog items have been added.$`
- alerts: `query.ala.blog.descr=Notify me when ALA Blog items are added.$`
- bie-index: `admin.ala.label=ALA admin functions$`
- biocache-service: `description.vernacular_name=The common name the ALA has matched this record to in the NSL$`
- cas: `ala.skin.orgShortName.ala=ALA$`
- cas: `screen.success.success=You, <strong>{0}</strong>, have successfully logged into the ALA's Central Authentication Service. However, you are seeing \$`
- cas: `screen.logout.success=You have successfully logged out of the ALA's Central Authentication Service. You may <a href="login">log in</a> again.$`
- cas: `screen.unavailable.header=ALA auth error$`
- cas: `screen.unavailable.heading=ALA auth is unable to process this request: "{0}:{1}"$`
- collectory-plugin: `public.map.header.des=Learn about the institution, the collections they hold and view records of specimens that have been digitised. Currently only the collections of ALA partners are shown. Over time this list will expand to include all natural history collections in Australia$`
- collectory-plugin: `reports.index.title=ALA Collections Reports$`
- collectory-plugin: `institution.isALAPartner.label=Partner$`
- collectory-plugin: `providerGroup.isALAPartner.label=Is Atlas Partner$`
- collectory-plugin: `manage.list.des07=You have the required role but are not listed as a contact with editor rights on any collection, institution or dataset. If you believe you should be, ask someone who is listed to add you as a contact. If you can't do that, click the support link below to send a request to the ALA support team$`
- collectory-plugin: `manage.index.title01=ALA Metadata Management$`
- downloads-plugin: `download.page.title=ALA Data Download$`
- downloads-plugin: `format.legacy=ALA Legacy Format$`
- downloads-plugin: `helpicon.legacy=<i class="fa fa-question-circle tooltips" data-content="The original ALA download format that contains <a href=''{0}?filter=dwcTerm:.*'' target='_fields'>Darwin Core</a>, <a href=''{0}?filter=assertion'' target='_fields'>data quality assertions</a> and <a href=''{0}?filter=name:[ce]l[0-9]*'' target='_fields'>sampling data</a>."></i>$`
- downloads-plugin: `downloads.fields.intro=This table provides information on the occurrence record field types and mappings between search terms, <abbr title="JavaScript Object Notation"><a href="https://en.wikipedia.org/wiki/JSON">JSON</a></abbr> output terms (<a href="http://api.ala.org.au/apps">see ALA web services</a>), download headers, readable names, descriptions, <a href="http://rs.tdwg.org/dwc/">Darwin Core (DwC)</a> terms and classes, as well as other miscellaneous attributes. Data is derived from the JSON web service: <a href="{0}">{0}</a>. More information can be found on the <a href='https://github.com/AtlasOfLivingAustralia/biocache-service/wiki/index-fields'>wiki page</a>.$`
- downloads-plugin: `download.confirm.emailed=An email containing a link to the download file will be sent to your email address (linked to your ALA account) when it is completed.$`
- spatial-hub: `202=This is a sandbox environment for data uploads, to allow users to view their data with ALA tools. This is currently an <strong>experimental</strong> feature of the Atlas.<br/>Uploaded data will be <strong>periodically cleared</strong> from the system.<br/>This tool accepts Excel spreadsheets and <a target="_blank" href="https://en.wikipedia.org/wiki/Comma-separated_values">CSV</a> files. For large files, its recommended that the files are <a target="_blank" href="https://en.wikipedia.org/wiki/Zip_(file_format)">zipped</a> before uploading.$`
- spatial-hub: `290=Welcome to ALA Spatial BETA.$`
- spatial-hub: `435=Search the ALA DOI service for species datasets$`
- specieslist-webapp: `public.lists.arg0=ALA$`
- specieslist-webapp: `listtooltip.spatial.portal.list=List generated on-the-fly in the ALA’s Spatial Portal$`
- specieslist-webapp: `listtooltip.profile.list=Lists used by the ALA’s Profile tool$`

- collectory-plugin: `public.map.header.title=Australia's natural history collections$`
- collectory-plugin: `public.map.header.des=Learn about the institution, the collections they hold and view records of specimens that have been digitised. Currently only the collections of ALA partners are shown. Over time this list will expand to include all natural history collections in Australia$`
- collectory-plugin: `admin.index.title02=Information about Australian biodiversity collections can be added and updated here$` 
- collectory-plugin: `map.js.contentline10=The Atlas of Living Australia$`
- collectory-plugin: `map.js.contentline11=Data Manager | Atlas of Living Australia$` 
- collectory-plugin: `change.js.transformer10=All Australian states are covered.$`
- collectory-plugin: `change.js.transformer11=Australian states covered include:$` 
- collectory-plugin: `zoom.to.australia=Zoom to Australia$` 
- downloads-plugin: `download.termsofusedownload.01=By downloading this content you are agreeing to use it in accordance with the Atlas of Living Australia$` 
- downloads-plugin: `downloads.fields.intro=This table provides information on the occurrence record field types and mappings between search terms, <abbr title="JavaScript Object Notation"><a href="https://en.wikipedia.org/wiki/JSON">JSON</a></abbr> output terms (<a href="http://api.ala.org.au/apps">see ALA web services</a>), download headers, readable names, descriptions, <a href="http://rs.tdwg.org/dwc/">Darwin Core (DwC)</a> terms and classes, as well as other miscellaneous attributes. Data is derived from the JSON web service: <a href="{0}">{0}</a>. More information can be found on the <a href='https://github.com/AtlasOfLivingAustralia/biocache-service/wiki/index-fields'>wiki page</a>.$` 
- spatial-hub: `15=Australia$`
- spatial-hub: `374=Australian iconic species$`
- specieslist-webapp: `conservationStatusAUS=Conservation Status in Australia$`
- specieslist-webapp: `threatened.list.tooltip=Species with any conservation status in Australia$`
- specieslist-webapp: `invasive.list.tooltip=Species with any invasive status in the Australian region$`
- specieslist-webapp: `iconic.species.title=Australian iconic species$`

## Additional issues

* https://github.com/AtlasOfLivingAustralia/collectory-plugin/labels/i18n
* biocache-hub: `map.spatialportal.btn.title = Continue analysis in ALA Spatial Portal`

## More info
Read more about [[LA internationalization|ALA-Internationalization-(i18n)]].