#DBSteward Crash Course

##Installing
The easiest way to install DBSteward and get rolling is via [PHP PEAR](http://pear.php.net).
The PEAR channel URL is http://pear.dbsteward.org/

Discover the channel and install DBSteward with the following commands:

    pear channel-discover pear.dbsteward.org
    pear install dbsteward/DBSteward


##Execution
With the pear package installed, now the dbsteward command line interface is available:

    dbsteward --xml=db/someapp_v1.xml


# Examples

## 1. Compiling someapp_v1.xml
https://github.com/nkiraly/DBSteward/blob/master/xml/someapp_v1.xml

This definition of a database contains 3 tables in the public schema, a session garbage collector function, and a search_results schema for the creation of temporary results tables.

To build this table, point dbsteward at the xml definition:

    dbsteward --xml=someapp_v1.xml 

Now you will see the artifacts from creating this database, and the SQL build file, someapp_v1_build.sql:

    $ ls -l
    total 17
    -rwxr--r--  1 nkiraly  nkiraly  4366 Jan 11 18:00 someapp_v1.xml
    -rw-r--r--  1 nkiraly  nkiraly  4478 Jan 11 18:05 someapp_v1_build.sql
    -rw-r--r--  1 nkiraly  nkiraly  4262 Jan 11 18:05 someapp_v1_composite.xml
    -rw-r--r--  1 nkiraly  nkiraly  1067 Jan 11 18:05 someapp_v1_slony.slonik


## 2. Comparing someapp_v1.xml to someapp_v2.xml\
https://github.com/nkiraly/DBSteward/blob/master/xml/someapp_v1.xml

https://github.com/nkiraly/DBSteward/blob/master/xml/someapp_v2.xml

Here we introduce someapp_v2.xml, it contains a new foreign key to a new table, user_access_level. In this example we see that a new column, email, has been added to the user table. A new table has also been added, and a new column user_access_level_id, keying to it. The new column has the same type as it's foreign key column. This is consistency enforcement by DBSteward. You cannot specify a column type when specifying a foreign keyed column.

Examining the output files, we have several useful artifacts, and runnable SQL DDL files: