## Installing
The easiest way to install DBSteward and get rolling is via [PHP PEAR](http://pear.php.net).
The PEAR channel URL is http://pear.dbsteward.org/

Discover the channel and install DBSteward with the following commands:

    pear channel-discover pear.dbsteward.org
    pear install dbsteward/DBSteward


## Execution
With the pear package installed, now the dbsteward command line interface is available:

    dbsteward --xml=db/someapp_v1.xml

