# General Use
## Shortcode
There is a shortcode for **demonstration purposes only**, if this ends up being used in the final site I will go apeshit.

```
[test-dropdowns]
```
This shortcode will display four dropdowns and a submit button, to demonstrate the search functionality.
It also contains a plain javascript example of how to implement the below endpoints.

## Endpoints
We have four endpoints, each providing data in json format to generate the dropdowns.
`<manufacturer>` in the below examples are manufacturer slugs, not the formatted names.

The `v1` endpoints return data for all vehicle types. The `v2` endpoints filter by vehicle type.

**The V3 endpoints filter by multiple vehicle type, and default to 'car'. Please use these going forward. Multiple types are specified using a comma separated list**

The API should always be called with a trailing slash when caching is desired.

#### Years
```
/wp-json/db-dropdowns/v1/years/
/wp-json/db-dropdowns/v2/years/<vehicle_type>/

// V3 examples
/wp-json/db-dropdowns/v3/years
/wp-json/db-dropdowns/v3/years/<vehicle_types>

/wp-json/db-dropdowns/v3/years/car
/wp-json/db-dropdowns/v3/years/car,motorbike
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
# for all vehicle types
$years = dbc_dropdown_list_all_years();
# for specific vehicle type
$years = dbc_dropdown_list_all_years($vehicle_type);
```

#### Manufacturers
```
/wp-json/db-dropdowns/v1/manufacturers/<year>/
/wp-json/db-dropdowns/v2/manufacturers/<vehicle_type>/<year>/

// V3 Examples
/wp-json/db-dropdowns/v3/manufacturers/<year>
/wp-json/db-dropdowns/v3/manufacturers/<year>/<vehicle_types>

/wp-json/db-dropdowns/v3/manufacturers/2024
/wp-json/db-dropdowns/v3/manufacturers/2024/car,motorbike
/wp-json/db-dropdowns/v3/manufacturers/2024/motorbike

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
/wp-json/db-dropdowns/v1/models/<year>/<manufacturer>/
/wp-json/db-dropdowns/v2/models/<vehicle_type>/<year>/<manufacturer>/

// V3 Examples
/wp-json/db-dropdowns/v3/models/<year>/<manufacturer>/
/wp-json/db-dropdowns/v3/models/<year>/<manufacturer>/<vehicle_type>

/wp-json/db-dropdowns/v3/models/2000/honda/
/wp-json/db-dropdowns/v3/models/2000/honda/car
/wp-json/db-dropdowns/v3/models/2000/honda/motorbike
```
This will return an array of modelsfor the year specified in JSON format, e.g.,
```
[
    {
        "name": "A4",
        "slug": "a4",
        "vehicle_type": "car",
        "prefix": "brands"
    },
    {
        "name": "A6",
        "slug": "a6",
        "vehicle_type": "car",
        "prefix": "brands"
    },
    {
        "name": "A8",
        "slug": "a8",
        "vehicle_type": "car",
        "prefix": "brands"
    },
    {
        "name": "Allroad",
        "slug": "allroad",
        "vehicle_type": "car",
        "prefix": "brands"
    },
    ...
]
```

#### All

```
/wp-json/db-dropdowns/v3/all/car/
/wp-json/db-dropdowns/v3/all/motorbike/
```

This returns a mega-combined format of all the data (ranging from 20 kb – 200 kb). It looks a bit like this:

```json
{
    "years": [
        1999, 2000, 2001, 2002, 2003, 2004
    ],
    "manufacturers": {
        "acura": [
            2000, 2001, 2002
        ],
        "audi": [
            1999, 2002, 2003, 2004
        ]
    },
    "models": {
        "acura": {
            "clx": [
                2000, 2001
            ],
            "cl": [
                2002
            ]
        },
        "audi": {
            "a1": [
                1999
            ],
            "a2": [
                2002, 2003, 2004
            ]
        }
    }
}
```

See <https://static.biscuits.digital/chipex/dropdowns/> ([index.html.txt](https://github.com/user-attachments/files/22621684/index.html.txt)) for a demo using this format.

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

# Version Differences
## V1
These are useable but deprecated. Please use V3.
These are likely to bring back a mix of unfiltered results.
## V2
Like V1 but with the ability to filter by vehicle type (car, motorbike, bicycle, colour, depending what is in database).
## V3 (Recommended)
Works in a similar way to V2 but with optional, multiple vehicle types.  These are provided as a comma separated list.