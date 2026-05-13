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

see https://github.com/chipex-biscuits/hreflangs/

### Shopify

see https://github.com/chipex-biscuits/hreflangs/

## Checking hreflang tags are good

### Using an online tool

see https://github.com/chipex-biscuits/hreflangs/

### Using local scripting

see https://github.com/chipex-biscuits/hreflangs/