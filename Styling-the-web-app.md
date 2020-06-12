# Styling these apps

All the applications retrieve a banner.html, head.html and footer.html that they use to format the pages.

## Basic styling

If you have installed the ala-demo, then these files should be located in the following directory:
```
/srv/living-atlas.org/www/ on this machine.
```

These applications are use a banner, footer and head html block that you can customise.

* banner.html - the top section added to all pages. Typically a navigation menu
* footer.html - the bottom section added to all pages. Typically a navigation menu
* head.html - a block of html that is added to the <head/> section added to all pages. This could include references to custom CSS.


## Examples

### GBIF Spain

* banner.html  https://datos.gbif.es/brand-2020-brunch/banner.html
* head.html https://datos.gbif.es/brand-2020-brunch/head.html
* footer.html https://datos.gbif.es/brand-2020-brunch/footer.html

### NBN UK

* banner.html  https://layout.nbnatlas.org/uk/commonui-bs3/banner.html
* head.html  https://layout.nbnatlas.org/uk/commonui-bs3/head.html
* head.html  https://layout.nbnatlas.org/uk/commonui-bs3/footer.html

### NBN Wales

* banner.html  https://layout.nbnatlas.org/wales/commonui-bs3/banner.html
* head.html  https://layout.nbnatlas.org/wales/commonui-bs3/head.html
* head.html  https://layout.nbnatlas.org/wales/commonui-bs3/footer.html

## Advanced styling

If you want to integrate also things like CAS authentication links, or language menus you need a more advanced banner/head/footer.

For instance `ala-bootstrap3` dependency library [replace](https://github.com/AtlasOfLivingAustralia/ala-bootstrap3/blob/887e3b7467454a8e5321a4b2d7a1e37f76b9c2d8/grails-app/taglib/au/org/ala/bootstrap3/HeaderFooterTagLib.groovy#L218) some `::tags::` when rendering the layout:

```
content = content.replaceAll(/::headerFooterServer::/, headerAndFooterBaseURL)
content = content.replaceAll(/::centralServer::/, alaBaseURL)
content = content.replaceAll(/::searchServer::/, bieBaseURL) // change for BIE to grailServerURL
(...)
content = content.replaceAll(/::loginURL::/, buildLoginLink(attrs))
content = content.replaceAll(/::logoutURL::/, buildLogoutLink(attrs))
content = content.replaceAll(/::loginStatus::/, signedInOutClass)
```

So this tags used in your header/footer/banner html files are replaced with the correct urls when rendered. See the use in [commonui-bs3-2019](https://github.com/AtlasOfLivingAustralia/commonui-bs3-2019/blob/master/banner.html#L55).

For information about how to add a lang selector, [[see this|ALA-Internationalization-(i18n)#ui-lang-selection-via-htmljs]].

## Clearing the header/footer cache during development

The header and footer is cached so during development you can call this
`http://collectory.your-l-a.site/headerFooter/clearCache`
do delete some service header/footer cache. [More details](https://github.com/AtlasOfLivingAustralia/ala-bootstrap3/blob/master/grails-app/controllers/au/org/ala/bootstrap3/HeaderFooterController.groovy).

## LA Base styling

The https://github.com/living-atlases/base-branding is a good start in order to have an advanced branding to start with. It uses ALA [commonui-bs3-2019](https://github.com/AtlasOfLivingAustralia/commonui-bs3-2019/) as dependency.