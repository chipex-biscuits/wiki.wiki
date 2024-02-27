## Shortcode
There is a shortcode for **demonstration purposes only**, if this ends up being used in the final site I will go apeshit.

```
[test-dropdowns]
```
This shortcode will display three dropdowns and a submit button, to demonstrate the search functionality.
It also contains a plain javascript example of how to implement the below endpoints.

## Endpoints
We have three endpoints, each providing data in json format to generate the dropdowns.
`<manufacturer>` in the below examples are manufacturer slugs, not the formatted names.

#### Years
```
/wp-json/db-dropdowns/v1/years
```
This will return an array of years in JSON format, e.g.,
```
[
    {
        "name": "2023",
        "slug": "2023"
    },
    {
        "name": "2022",
        "slug": "2022"
    },
    {
        "name": "2021",
        "slug": "2021"
    },
    {
        "name": "2020",
        "slug": "2020"
    },
    ...
]
```

Being the starting dropdown, years can also be hardcoded into your template using the following function:
```
$years = dbc_dropdown_list_all_years();

```

#### Manufacturers
```
/wp-json/db-dropdowns/v1/manufacturers/<year>
```
This will return an array of manufacturers for the year specified in JSON format, e.g.,
```
[
    {
        "name": "Acura",
        "slug": "acura"
    },
    {
        "name": "Alfa Romeo",
        "slug": "alfa-romeo"
    },
    {
        "name": "Audi",
        "slug": "audi"
    },
    {
        "name": "BMW",
        "slug": "bmw"
    },
    ...
```

#### Models
```
/wp-json/db-dropdowns/v1/models/<year>/<manufacturer>
```
This will return an array of manufacturers for the year specified in JSON format, e.g.,
```
[
    {
        "name": "A4",
        "slug": "a4"
    },
    {
        "name": "A6",
        "slug": "a6"
    },
    {
        "name": "A8",
        "slug": "a8"
    },
    {
        "name": "Allroad",
        "slug": "allroad"
    },
    ...
]
```

## Results Page

The results page url is formatted as such:
```
/brands/audi/a8/?year=2002
```
In this example:
- `brands` is our brands slug
- `audi` is our manufacturer slug
- `?year=2002` is a query variable appended to the url to dicture the year

This will take us to our normal model page, which can typically be found by navigating down the Manufacturer list pages through to the model pages.  These pages normally will show all colours for that manufacturer/model, but if a year is provided via the query variable in the url then it will filter to show only the colours for that year.
It will also append the year onto the page title, e.g.,
![image](https://github.com/neilzilla/chipex-db-colours/assets/903045/b540f100-d237-4b52-9610-50a75a87b578)

These pages have canonical links back to the standard model page for all years.

