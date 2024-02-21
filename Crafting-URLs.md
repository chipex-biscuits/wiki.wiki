## Url Format
When dealing with dynamic data, be it manufacturers, models or products, we can craft the urls in the following format.

Each dynamic page url follows this hierarchey
```
/<dynamic-prefix>/<manufacturer>/<model-or-colour>
```

## Examples
e.g., In the below examples, the dynamic prefix is brands

BMW manufacturer page
```
/brands/bmw/
```

BMW 1 Series model page
```
/brands/bmw/1-series/
```

BMW Crystal White Pearl Tricoat product page
```
/brands/bmw/crystal-white-pearl-tricoat-b96-b97-c02
```

## Prefix function
In the above examples and wherever dynamic data is used it is normally obvious where the slugs for manufacturer and model pages originate.

In order to get the prefix to build full urls, we have the below function.
```
dbc_get_prefix()
```