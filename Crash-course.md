#DBSteward Crash Course


##Installing via Composer
Installing DBSteward as a [Composer] (https://getcomposer.org/) global [vendor binary] (https://getcomposer.org/doc/articles/vendor-binaries.md) allows you to use the bin/dbsteward file anywhere, and track master branch if that better suits you.
```bash
composer global require nkiraly/dbsteward:dev-master
```

Or, install a particular version:
```bash
composer global require nkiraly/dbsteward:1.3.8
```

You may need to add the composer bin path to your PATH environment variable to streamline dbsteward usage:
```bash
export PATH=$PATH:~/.composer/vendor/bin
```

With the composer global vendor binary installed, now you can run by just referring to the vendor binary as **dbsteward**. See [Using DBSteward](https://github.com/nkiraly/DBSteward/wiki/Crash-course#using-dbsteward).

##Updating via Composer
Updating your composer global package is as easy as re-requiring the global nkiraly/dbsteward package and specifying the version you want to switch to using:
```bash
composer global require nkiraly/dbsteward:1.3.8
```

Or, if you have several global composer dependencies, do a global update:
```bash
composer global update
```

To see what version / tag of DBSteward you have installed globally, use show:
```bash
composer global show -i
```

##Installing via PEAR
To install DBSteward and get rolling via [PHP PEAR](http://pear.php.net),

The PEAR channel URL is http://pear.dbsteward.org/

Discover the channel and install DBSteward with the following commands:

```bash
pear channel-discover pear.dbsteward.org
pear install dbsteward/DBSteward
```

With the PEAR package installed, now you can refer to the dbsteward binary with just **dbsteward**. See [Using DBSteward](https://github.com/nkiraly/DBSteward/wiki/Crash-course#using-dbsteward).

##Upgrading via PEAR
If your workstation already has PEAR and a version of DBSteward installed, these pear commands will ensure that the DBSteward PEAR channel is up to date and you are running the latest version.

```bash
sudo pear clear-cache
sudo pear channel-update pear.dbsteward.org
sudo pear remote-list -c dbsteward
sudo pear upgrade dbsteward/DBSteward
```

Example in action on a workstation:
```bash
[nicholas.kiraly@bludgeon ~]$ sudo pear clear-cache
reading directory /tmp/pear/cache
4 cache entries cleared
 
[nicholas.kiraly@bludgeon ~]$ sudo pear channel-update pear.dbsteward.org
Updating channel "pear.dbsteward.org"
Channel "pear.dbsteward.org" is up to date
 
[nicholas.kiraly@bludgeon ~]$ sudo pear remote-list -c pear.dbsteward.org
Channel pear.dbsteward.org Available packages:
==============================================
Package   Version
DBSteward 1.3.7
 
[nicholas.kiraly@bludgeon ~]$ sudo pear upgrade dbsteward/DBSteward
Nothing to upgrade
```


##Using DBSteward
With the pear package installed, now the dbsteward command line interface is available:

    dbsteward --xml=db/someapp_v1.xml


## Examples

### 1. Compiling someapp_v1.xml
Some application, version 1, has a database backend, defined in someapp_v1.xml

https://github.com/nkiraly/DBSteward/blob/master/xml/someapp_v1.xml

This definition of a database contains 3 tables in the public schema, a session garbage collector function, and a search_results schema for the creation of temporary results tables.

To build this table, point dbsteward at the xml definition:

    dbsteward --xml=someapp_v1.xml

Now you will see the artifacts from creating this database, and the SQL build file, someapp_v1_build.sql:

    $ ls -l
    -rwxr--r--  1 nkiraly  nkiraly  4366 Jan 11 18:00 someapp_v1.xml
    -rw-r--r--  1 nkiraly  nkiraly  4478 Jan 11 18:05 someapp_v1_build.sql
    -rw-r--r--  1 nkiraly  nkiraly  4262 Jan 11 18:05 someapp_v1_composite.xml
    -rw-r--r--  1 nkiraly  nkiraly  1067 Jan 11 18:05 someapp_v1_slony.slonik

1. **someapp_v1.xml** - definition of someapp database structure
2. **someapp_v1_composite.xml** - the composite of someapp_v1.xml as DBSteward parsed and understood it, for debugging or recycling
3. **someapp_v1_slony.slonik** - slonik script for use with Slony-I replication of someapp tables
4. **someapp_v1_build.sql** - SQL DDL to create the someapp database
  * create schemas, grants to them
  * create database functions, grants to them
  * create tables, grants to them
  * add table primary and foreign keys
  * insert statically defined table row data
  * match serial primary key to statically defined table row data


### 2. Comparing someapp_v1.xml to someapp_v2.xml
New features and database constraints have been added to someapp, in someapp version 2, defined as someapp_v2.xml.

https://github.com/nkiraly/DBSteward/blob/master/xml/someapp_v1.xml

https://github.com/nkiraly/DBSteward/blob/master/xml/someapp_v2.xml

someapp_v2.xml contains a new foreign key to a new table, user_access_level. In this example we see that a new column, email, has been added to the user table. A new table has also been added, and a new column user_access_level_id, keying to it. The new column has the same type as it's foreign key column. This is consistency enforcement by DBSteward. You cannot specify a column type when specifying a foreign keyed column.

To difference v1 and v2, feed the files to dbsteward CLI:

    dbsteward --oldxml=someapp_v1.xml --newxml=someapp_v2.xml

Examining the output files, we have several useful artifacts, and runnable SQL DDL files:

    $ ls -l
    -rwxr--r--  1 nkiraly  nkiraly  4366 Jan 11 18:00 someapp_v1.xml
    -rw-r--r--  1 nkiraly  nkiraly  4262 Jan 11 18:51 someapp_v1_composite.xml
    -rwxr--r--  1 nkiraly  nkiraly  5391 Jan 11 18:44 someapp_v2.xml
    -rw-r--r--  1 nkiraly  nkiraly  5281 Jan 11 18:51 someapp_v2_composite.xml
    -rw-r--r--  1 nkiraly  nkiraly   233 Jan 11 18:51 upgrade_stage1_slony.slonik
    -rw-r--r--  1 nkiraly  nkiraly  1211 Jan 11 18:51 upgrade_stage1_schema1.sql
    -rw-r--r--  1 nkiraly  nkiraly   894 Jan 11 18:51 upgrade_stage2_data1.sql
    -rw-r--r--  1 nkiraly  nkiraly  1387 Jan 11 18:51 upgrade_stage3_slony.slonik
    -rw-r--r--  1 nkiraly  nkiraly   519 Jan 11 18:51 upgrade_stage3_schema1.sql
    -rw-r--r--  1 nkiraly  nkiraly   440 Jan 11 18:51 upgrade_stage4_data1.sql


1. **someapp_v1.xml** - old definition of someapp database structure
2. **someapp_v2.xml** - new definition of someapp database structure
3. **someapp_v1_composite.xml** - the composite of someapp_v1.xml as DBSteward parsed and understood it, for debugging or recycling
4. **someapp_v2_composite.xml** - the composite of someapp_v2.xml as DBSteward parsed and understood it, for debugging or recycling
5. **upgrade_stage1_slony.slonik** - slonik script for use with Slony-I replication, first step: forget about old table that are about to be removed
6. **upgrade_stage1_schema1.sql** - first step in upgrading someapp to v2
  * add the new table user_access_level
  * add the new column email
  * add the new column user_access_level_id
  * because a default value is defined for user_access_level_id, a statement to update all existing rows to the default has been generated
  * add constraint that the new column is foreign keyed to new table column specified
  * add application grants to new table
  * note that the NOT NULL is not applied to the table yet
7. **upgrade_stage2_data1.sql** - second step in upgrading someapp to v2
  * add rows defined in the XML to the table user_access_level
8. **upgrade_stage3_slony.slonik** - slonik script for use with Slony-I replication, second step: add new tables that are now to be replicated
9. **upgrade_stage3_schema1.sql** - third step in upgrading someapp to v2
  * now that foreign key values are available, set user_access_level_id NOT NULL
10. **upgrade_stage4_data1.sql** - fourth step in upgrading someapp to v2
  * no statically defined data to delete in v1 to v2 upgrade
