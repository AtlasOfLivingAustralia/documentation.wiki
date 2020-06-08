## List of cases of customisation

### generic-hub web app

To add a case, create a new list item below and link it to a new Markdown file prefixed with 'case-'.

#### [[France|http://portail.gbif.fr/]]

* List of specific customizations in the Data Portal of GBIF France :

> 1. General customizations:

> * The menu is add in the layout file ; layoutBody : call the other layouts to display the page. In this way, the header et footer layout are the same on all the website.

> * add 2 filters to the collectory-hub public page: paleontology and fungi.

>Here are the files (on the web-app folder) when the modifications are be made :

>https://github.com/gbiffrance/gbiffrance-collectory/blob/master/web-app/css/generic.css#L874 - Lines 874-882

>https://github.com/gbiffrance/gbiffrance-collectory/blob/master/web-app/js/map.js#L980 - Lines 980-982
