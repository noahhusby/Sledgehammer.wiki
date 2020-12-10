# Configuring the remote MySQL Database
The SQL implementation can be used to sync data between a multi-proxy setup.

### MySQL Config (sledgehammer.cfg)
```yml
##########################################################################################################
# mysql database
#--------------------------------------------------------------------------------------------------------#
# Settings for the MySQL Database
##########################################################################################################

"mysql database" {
    # Should SQL be used to synchronize/store data? [default: false]
    B:"Enable SQL"=false

    # The host IP for the database. [default: 127.0.0.1]
    S:Host=127.0.0.1

    # The port for the database. [range: 0 ~ 65535, default: 3306]
    I:Port=3306

    # The username for the database. [default: ]
    S:Username=

    # The password for the database. [default: ]
    S:Password=

    # The name of the database. [default: ]
    S:Database=

    # How often SH should automatically refresh storage data (in seconds). [range: 10 ~ 3600, default: 30]
    I:"Auto Load Time"=30
}
```
**There is no need to configure the database. Sledgehammer will automatically create the table.**
Note: When MySQL is enabled, data will still be stored locally, but it will be loaded from SQL by default

* Auto Load Time - This config option is active whether SQL is enabled or not. All storage will be automatically reloaded on this interval.