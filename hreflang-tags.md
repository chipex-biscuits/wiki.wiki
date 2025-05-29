## Description

There are two hreflang spreadsheets:

- `HREFLANGS_MASTER_SPREADSHEET_CHIPEX.csv`
- `HREFLANGS_MASTER_SPREADSHEET_TUPF.csv`

They currently reside on the GitHub repository <https://github.com/chipex-biscuits/hreflangs>. Ask Neil or Alfie for access.

They look like this.

| en | x-default | en-AU | de | … |
| --- | --- | --- | --- | --- |
|https://chipex.co.uk/|https://chipex.co.uk/|https://au.chipex.com/|https://de.chipex.com/|…|
|https://chipex.co.uk/blogs/news|https://chipex.co.uk/blogs/news|https://au.chipex.com/blogs/news|https://de.chipex.com/blog/|…|
|https://chipex.co.uk/pages/acura|https://chipex.co.uk/pages/acura|https://au.chipex.com/pages/manufacturer-acura|https://de.chipex.com/alle-automarken/acura/|…|
|…|…|…|…|…|

A URL and a language combines to be a list of hreflang tags, i.e., visiting http://de.chipex.com/ should generate the following hreflang tags:

```html
<link rel="alternate" hreflang="en" href="http://chipex.co.uk/" />
<link rel="alternate" hreflang="x-default" href="http://chipex.co.uk/" />
<link rel="alternate" hreflang="en-AU" href="http://au.chipex.com/" />
<link rel="alternate" hreflang="de" href="http://de.chipex.com/" />
```

The titles (languages) are either [ISO 639 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) or a locale which is a combination of one [ISO 639 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) and one [ISO 3166 country code](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes).

## Spreadsheet/hreflang rules

In this spreadsheet:

- if a language appears, it should have one column without a country suffix (i.e., use `fr and fr-CA` *not* `fr-FR and fr-CA` alone)
- hreflangs should use HTTPS *not* HTTP
- hreflangs should use the "canonical" page
  - for WordPress, this usually ends in a slash `/`
  - for Shopify, this usually *does not* end in a slash `/` (apart from the root/homepage)

## Installing the hreflangs onto the sites

### WordPress

1. visit `/wp-admin/admin.php?page=hreflang_config`
1. upload CSV/spreadsheet
1. download to verify addition
1. test by visiting a site from the spreadsheet and checking HREFLANG tags exist in `<head>`

### Shopify

1. send the updated spreadsheet to [Alfie](mailto:alfie@biscuits.digital) who will add it to the Shopify sites
1. wait for confirmation
1. test by visiting a site from the spreadsheet and checking HREFLANG tags exist in `<head>`

## Checking hreflang tags are good

### Using an online tool

Use a tool like <https://technicalseo.com/tools/hreflang/>.

You may have to wait [an unspecified amount of time from a few minutes to a few days], as some sites (fr/de/se?) have a page cache that is long-lived. However, you might be able to verify the tags using your web browser just fine. This cache can also be reset upon request.

### Using local scripting

You can run something like this to quickly check all sites have what you expect.

```bash
sites='  
  Shopify
https://chipex.co.uk/
https://au.chipex.com/
https://chipex.es/
  WordPress server 1
https://chipex.com/
https://eu.chipex.com/
https://it.chipex.com/
  WordPress server 2
https://fr.chipex.com/
https://se.chipex.com/
https://de.chipex.com/'

while read url; do
  echo "${url}"
  curl -s "${url}" | hxnormalize -x -l 240 | grep "HREFLANG" -A4
  echo -e "\n"
done <<<$(echo "${sites}" | grep '^[^ ]')
```

## hreflang tags for dynamic pages

Since the hreflang matrix has to be manually created, you must check that the pages you refer to in it actually exist (are not 404s), not to mention that they backlink properly.

For the dynamic pages, this is a lot to check.

To see the brands for WordPress pages, you can download the sitemaps, and do something like:

```bash
$ curl -s https://chipex.com/car-manufacturer-sitemap.xml | pcregrep -o1 '<loc>([^>]*)</loc>'
https://chipex.com/brands/acura/
https://chipex.com/brands/alfa-romeo/
https://chipex.com/brands/amc/
…
$ curl -s https://chipex.com/car-manufacturer-sitemap.xml | pcregrep -o1 '<loc>([^>]*)</loc>' | pcregrep -o1 '([^\/]*)\/?$'
acura
alfa-romeo
amc
…
```

For the Shopify sites, you could do something like:

```bash
$ curl https://chipex.co.uk/pages/touch-up-paint | hxnormalize -x -l 240 | hxselect -s '\n' -c '.touch-up-paint-brand-section .touch-up-paint-brand-image a::attr(href)'
https://chipex.co.uk/pages/acura
https://chipex.co.uk/pages/alfa-romeo
https://chipex.co.uk/pages/alpine
$ curl https://chipex.co.uk/pages/touch-up-paint | hxnormalize -x -l 240 | hxselect -s '\n' -c '.touch-up-paint-brand-section .touch-up-paint-brand-image a::attr(href)' | sed 's+.*/++'
acura
alfa-romeo
alpine
```
