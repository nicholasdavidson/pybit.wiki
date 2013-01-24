The Debian packaging of pybit-web uses dbconfig-common to configure the database.

For a local postgres instance, choose the unix socket option and the default ident authentication, then postgres as the database administrative user and www-data as the pybit-web database user. You can use whatever name you prefer for the pybit-web database itself.

Note: Ensure that the **www-data** user is specified or apache will not be granted permission to use the database connection. It's not enough to just set the user to www-data in `/etc/pybit/web/web.conf` - this setting is correct but needs postgres to be configured to allow access to www-data.

Also check that the pybit-web database owner is set to www-data and that all the tables in the database have the owner set to www-data. Use `ALTER DATABASE OWNER <name> TO "www-data"` and `ALTER TABLE <name> OWNER to "www-data"` if necessary.

