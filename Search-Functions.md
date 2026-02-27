# Setup

The search functionality has a template that needs creating and then setting in the `DB Colour Pages` settings.

![image](https://github.com/neilzilla/chipex-db-colours/assets/903045/667e0c26-b2e1-4e34-ac7f-0a8dfc2ae051)

![image](https://github.com/neilzilla/chipex-db-colours/assets/903045/67e46368-3ce0-4a72-9b76-2b83be087c37)

The search results code **will only show results when used on this page** and will not function without setting it.

This selected page (Search Template) is also used behind the scenes to construct the relevant links for pagination.

# Test Shortcodes
These shortcodes can be used to get an idea of how the search function works, and also provide example code for usage.

### Test Search Box
```
[test-search-box]
```
This will output a small search form for searching colour codes.

The source for this shortcode can be found `<db-colours-plugin>/templates/test-search-box.php`.

### Test Search Results
```
[test-search-results]
```
This will out put the search page results and can only be used on the designated search template (results will be empty if used elsewhere).

This also has an example of pagination.

The source for this shortcode can be found `<db-colours-plugin>/templates/test-search-results.php`.


# Functional Components

### Get Paint Search
`dbc_get_paint_search()`

This returns the main search result data already processed and ready to be displayed.

When used on the correct search page, this function will parse the query string variables `paint_search` and `paint_page` and return an array of the relevant data to display.

Example url: `http://chipex.test/search/?paint_search=arctic&paint_page=2`

change the `De-duplicate colours with images` setting on the plugin settings pages to split colours by distinct `image_path`s.

`image_path` must be prepended with the relevant CDN where the images are hosted, i.e., `https://cdn.chipex.com/bicycle/` for bicycle images.

Returned array:
```
[
  "search_page" => "http://chipex.test/search/",
  "search_query" => "arctic",
  "total_results" => 183,
  "total_pages" => 4,
  "current_page" => 2,
  "current_result_start" => 51,
  "current_result_end" => 100,
  "next_page" => 3,  // or null if current page is last
  "next_page_link" => "http://multisite.test/search/?paint_search=arctic&paint_page=3", // or null if current page is last
  "prev_page" => 1,  // or null if current page is first
  "prev_page_link" => "http://multisite.test/search/?paint_search=arctic&paint_page=1", // or null if current page is first
  "first_page" => 1,
  "first_page_link" => "http://multisite.test/search/?paint_search=arctic&paint_page=1",
  "last_page" => 4,
  "last_page_link" => "http://multisite.test/search/?paint_search=arctic&paint_page=4",
  "results" => [
    [
      "manufacturer" => "Chevrolet",
      "manufacturer_slug" => "chevrolet",
      "model" => "Corvette",
      "model_slug" => "corvette",
      "colour" => "Arctic White",
      "colour_slug" => "arctic-white-g8g-wa9567-10",
      "hex" => "#F9FBFD",
      "code" => "G8G/WA9567/10",
      "years" => "1989,1990,1991,1992,1993,1994,1995,1996,1997,1998,1999,2000,2004,2005,2006,2007,2008,2009,2010,2011,2012,2013,2014,2015,2016,2017,2018,2019,2020,2021,2022,2023",
      "image_url" => "images2.giant-bicycles.com/w_2000,q_80/dbuqxmjgvgskfetsvk2g/2310162118.jpg"
    ],
    ...
  ]
]
```

The above data should prove enough to create pagination elements.

### Get Search URL

`dbc_get_search_url()`

This function will return the search page url, e.g., `http://chipex.test/search/`.

Append the following query variables to this url:

`paint_search` for the search term

`paint_page` for the paginated page (optional)

`paint_manufacturer` to search within a manufacturer (this is manufacturer slug) (optional)

e.g., `http://chipex.test/search/?paint_search=369&paint_page=2`
e.g., `http://chipex.test/search/?paint_search=369&paint_page=1&paint_manufacturer=renault`

A simple search form can be created as such
```
<form method="/search-template" action="GET">
  <input type="hidden" name="paint_manufacturer">
  <input type="text" name="paint_search">
  <button type="submit">Search</button>
</form>
```

An example of a search input with a dropdown to select manufacturer can be found [here](https://github.com/neilzilla/chipex-db-colours/blob/7452d1d8f53c495e894abba8fa7fa5cc37755b73/templates/test-search-box.php#L1-L15)

### Get Manufacturer Search

`dbc_get_manufacturer_search('all')`

```php
(
    [0] => Array
        (
            [manufacturer_name] => Alpine
            [manufacturer_slug] => alpine
            [vehicle_type] => car
            [logo] => Array
                (
                    [src] => https://cdn.chipex.com/logos/alpine_black.svg
                    [width] => 
                    [height] => 
                    [resized] => 
                    [other_sizes] => Array
                        (
                        )

                )
            [alt_logo] => Array
                (
                    [src] => https://cdn.chipex.com/logos/alpine_white.svg
                    [width] => 
                    [height] => 
                    [resized] => 
                    [other_sizes] => Array
                        (
                        )

                )
            [url] => http://chipex-uk.test/brands/alpine/
        )
)
```

### Get Model Search

`dbc_get_model_search('all')`

```php
(
    [0] => Array
        (
            [manufacturer_name] => BMW
            [manufacturer_slug] => bmw
            [vehicle_type] => car
            [model_name] => ALPINA B7
            [model_slug] => alpina-b7
            [logo] => Array
                (
                    [src] => https://cdn.chipex.com/logos/bmw_black.svg
                    [width] => 
                    [height] => 
                    [resized] => 
                    [other_sizes] => Array
                        (
                        )

                )

            [alt_logo] => Array
                (
                    [src] => https://cdn.chipex.com/logos/bmw_white.svg
                    [width] => 
                    [height] => 
                    [resized] => 
                    [other_sizes] => Array
                        (
                        )

                )

            [url] => http://chipex-uk.test/brands/bmw/alpina-b7/
        )

    [1] => Array
        (
            [manufacturer_name] => BMW
            [manufacturer_slug] => bmw
            [vehicle_type] => car
            [model_name] => ALPINA B6
            [model_slug] => alpina-b6
            [logo] => Array
                (
                    [src] => https://cdn.chipex.com/logos/bmw_black.svg
                    [width] => 
                    [height] => 
                    [resized] => 
                    [other_sizes] => Array
                        (
                        )

                )

            [alt_logo] => Array
                (
                    [src] => https://cdn.chipex.com/logos/bmw_white.svg
                    [width] => 
                    [height] => 
                    [resized] => 
                    [other_sizes] => Array
                        (
                        )

                )

            [url] => http://chipex-uk.test/brands/bmw/alpina-b6/
        )
)
```