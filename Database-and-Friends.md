# Database and Friends

## The website(s) and colour databases
Each website can connect to a different colour database, this allows for us to have regional differences in our products.

On the live site, all our databases are on the same server, and we can select which database we wish to use by name. We do this in the DB Colour Pages -> General Config menu page.

![image](https://github.com/chipex-biscuits/wiki/assets/903045/c707afc9-3ca7-4104-bc7c-14af877c38a3)

On our staging sites or local sites, we can set an external database to use via a `db_config.php` file, which should be placed in the db_colours plugin folder.
It should define a variable as shown below:
```php
<?php
    $db_config = [
        "host" => "database-1.rds.amazonaws.com",
        "name" => "colours_db",
        "username" => "admin",
        "password" => "82dj892j892"
    ];
```

When this is set up correctly, the General Config page will show as below.

![image](https://github.com/chipex-biscuits/wiki/assets/903045/0cd5d852-9f40-48b5-b65d-1e8e5e450990)

When using a `db_config.php` file, the database name in the above image is ignored.

If using a multisite, using `db_config.php` will mean you can only use the database set up in this file across all sites - this is fine for staging most of the time.
When using a multisite with the database name config, this is saved per site and allows us to use a different database per site.


## Connecting to the database via a port tunnel

Given a database config such as:

```php
<?php
    $db_config = [
        "host" => "database-1.rds.amazonaws.com",
        "name" => "colours_db",
        "username" => "admin",
        "password" => "82dj892j892"
    ];
```

On a server called, e.g., `biscuits.staging`, you can access the database via a port tunnel by creating a port tunnel

```bash
ssh -L 3306:database-1.rds.amazonaws.com:3306 biscuits.staging
```

...and then connecting to the database 'as normal' on `localhost:3306`.

## Database Metrics

There are two databases involved, the WordPress database, and the colours database.

To enable database logging, add/change a line in `wp-config.php`

```php
define('SAVEQUERIES', true);
```

This makes the [`wpdc` object](https://developer.wordpress.org/reference/classes/wpdb/) log database calls to an array, and then [this code](https://github.com/neilzilla/chipex-db-colours/blob/bf53a59fcb0329ebcedb9f60fc48aae74958bd3c/lib/db_data.php#L34-L65) concatenates the data to a log file.

Note that you must send the header `X-BISCUITS-DEBUG-DUMP: 1` (or an arbitrary value) to enable the logging. For example, to log the homepage:

```bash
curl --header "X-BISCUITS-DEBUG-DUMP: 1" "https://chipex.biscuits.build/" > /dev/null
```

### Generating a log file

1. Visit a page
1. View log file in `<plugin folder>/query-logs/<queries.log>`

### Format

The format of this log file is, where all times are in seconds:

```csv
database name ##!!## query ##!!## query_time ##!!## query_callstack ##!!## query_start ##!!## query_data ##!!## "Array"
```

Example:

```csv
chipex-local##!!##SELECT option_name, option_value FROM wp_options WHERE autoload = 'yes'##!!##0.002457857131958##!!##require('wp-blog-header.php'), require_once('wp-load.php'), require_once('wp-config.php'), require_once('wp-settings.php'), wp_not_installed, is_blog_installed, wp_load_alloptions##!!##1707845069.8172##!!##Array
```

### Metrics

Many metrics can be gleamed from this log file. The easiest way is using a BASH shell.

For example:

#### Get (proxy for) page load time

i.e., the difference between "first request start time" and "last request start time"

```bash
cat <queries.log> | awk -F '##!!##' 'NR == 1 {first = $5} {last=$5} END {print last - first}'
```

#### Get summed time for all requests

```bash
cat <queries.log> | awk -F '##!!##' '{sum += $3} END {print sum}'
```

#### Show all queries with `WP_DCB...` in the call stack

```bash
cat <queries.log> | grep "WP_DBC"
```

#### Get summed time for all queries with `WP_DCB...` in the call stack

```bash
cat <queries.log> | grep "WP_DBC" | awk -F '##!!##' '{sum += $3} END {print sum}'
```

#### Show all queries relating to specific database

For example, a database called `chipex-local`

```bash
cat <queries.log> | awk -F '##!!##' '/^chipex-local/'
```

#### Sort queries by query time

To sort, prepend a value to the start and then use `sort -n` (-n for numeric). For example, by query time

```bash
cat queries-__.log | awk -F '##!!##' '{print $3 " ##!!##" $0}' | sort -n 
```

### A more automatic process

A command could be combined using, for example, `curl` to request the page, and then appending a log file parsing command (like `curl ...; cat <queries.log>`). I have not got this to work, and there may be race conditions as PHP takes a second to write the `<queries.log>` file. Slightly more manually is OK for now.
