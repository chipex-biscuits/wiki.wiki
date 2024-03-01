This is the decided database structure at present.  It also talks briefly about theorized scalability of servers.

```mermaid
classDiagram
    EC2Webserver_1 <--> RDSDatabaseServer
    EC2Webserver_2 <--> RDSDatabaseServer
    BackendServer <--> RDSDatabaseServer

    class EC2Webserver_1{
        WordPress files
        Media files
    }
    class EC2Webserver_2{
        WordPress files
        Media files???
    }
    class RDSDatabaseServer{
        WPDB WordPress database
        WPDB Copy database
        PDDB Paint Database UK
        PDDB Paint Database US
        PDDB Paint Database ...
    }
    class BackendServer{
        WordPress files
    }
```

# Servers / Components
- Webserver (EC2)
- Database Server (RDS)

# Webserver
- This contains our wordpress files only.
- This also includes our media at present.

# Database Server
- This contains our wordpress database (in one database, the tables for each multisite)
- Contains our copy database (in the wordpress database, as a custom created table)
- This will contain a database for each paint 'database' (each 'paint database' is really a collection of tables that can be queried)

# Scalability
Having it separated in this way allows the following benefits:
- If we need to handle more page requests we can spin up more Webserver instances and load balance, as they will all be based off the same database.
- If we need to handle more database requests we can spin up more Database instances.
- If we need a separate instance for backend processes, we can spin up a server just for backroom use as they all use the same databases (we can sepparate high usage php tasks to a separate server).

# Colour Database Switching
Using this setup, we can swap in different paint databases.
- Each database is on the same server, so we can use the same login credentials as Wordpress to access our database.
- By keeping each colour directory (directory is a better word that database for this purpose) in it's own database, we can keep the table names the same and only change the database name to swap between databases.
- If all we need to config our database is the table name, we can store this as a config option in Wordpress' own database, unique to each site.
- By having all our copy in the same database, we can in theory upload multiple languages at once if needed.

# Media Storage
The missing piece of this puzzle (and the one not yet implemented) is media storage.  If we spin up multiple webservers, then we assume we would have to keep the media in sync (the config is in sync as they all share the same database).  We could do this by using S3 buckets in AWS to store our media.

This is something to investigate before production.

