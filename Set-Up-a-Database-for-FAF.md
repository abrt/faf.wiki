This guide will show you how to set up a database for FAF from scratch if you are not familiar with any of the database engines. If you need an advanced database setup, you most probably know how to do it. The only requirements on FAF side are a read-write database and an appropriate RFC1738-formatted URL in `/etc/faf/faf.conf` (`Storage` section, `ConnectString` option).

If you are using a database engine not mentioned here and you would like to add a simplistic setup guide, feel free to ping us so that we can add it.

Only Fedora 21 and RHEL/CentOS/Scientific 7 were tested. You may need to use equivalent alternatives when using a different system.

## PostgreSQL
PostgreSQL is the preferred (and best tested) database engine. You need to install `postgresql-server`, `postgresql`, `python-psycopg2` and `postgresql-semver` packages:<br />
`# yum install postgresql-server postgresql python-psycopg2 pg-semver`<br />
Next you need to initialize the postgresql database:<br />
`# service postgresql initdb`<br />
Then start the service:<br />
`# service postgresql start`<br />
And maybe enable it after reboot:<br />
`# chkconfig postgresql on`<br />
When the database enging is running, you need to create a user and an actual database for FAF. Become `postgres` user and use the command line utility `psql` to do that. Type in the following commands:<br />
`CREATE USER faf;`<br />
`CREATE DATABASE faf;`<br />
`GRANT ALL PRIVILEGES ON DATABASE faf TO faf;`<br />
As the `faf` user in the `faf` database `CREATE EXTENSION semver;` (you might need to make the faf user superuser: `ALTER USER faf WITH superuser;`)<br />
If everything works you should see something like this:
```
# sudo -u postgres psql
psql (9.2.4)
Type "help" for help.

postgres=# CREATE USER faf;
CREATE ROLE
postgres=# CREATE DATABASE faf;
CREATE DATABASE
postgres=# GRANT ALL PRIVILEGES ON DATABASE faf TO faf;
GRANT
postgres=# \q

# sudo -u faf psql
psql (9.2.4)
Type "help" for help.

postgres=# CREATE EXTENSION semver;
CREATE EXTENSION
postgres=# \q
```
As PostgreSQL defaults to `ident` authentication, which will map unix user names into PostgreSQL user names, unix user `faf` has now all required privileges on `faf` database. The last thing you need to do is update the `/etc/faf/faf.conf` file. Under `Storage` section, there is `ConnectString` option, which in this case should equal to<br />
`postgresql:///faf`<br />
This is the default, so if you did not touch the default config at all, there is a high chance it will work without touching `/etc/faf/faf.conf`.

## MySQL / MariaDB
Despite their high popularity, FAF is not able to run on neither MySQL nor MariaDB at the moment.
The first reason is the lack of a semantic versioning extension. Also, there are several engine-specific limitations that FAF does not respect (64K maximum row size, 768B maximum primary key size, and probably more of them). Although we would like to add the support, the issue has a quite low priority. Anybody interested in porting FAF to MySQL / MariaDB is welcome.

## SQLite
SQLite is not supported due to the lack of a semantic versioning extension.