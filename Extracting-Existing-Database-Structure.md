What if you have a project and you want to manage database changes with DBSteward, but don't want to redefine your tables?

*DBSteward can extract the structure for you!*


# Schema Extraction
## To extract the structure of the database:
>  dbsteward --sqlformat=pgsql8 --dbschemadump
>  --dbhost=db.dev --dbname=some_app --dbuser=nkiraly --dbpassword=lol
>  --outputfile=some_app_structure.xml

## To extract from a MySQL database is similar:
>  dbsteward --sqlformat=mysql5 --dbschemadump
>  --dbhost=db.dev --dbname=some_app --dbuser=nkiraly --dbpassword=lol
>  --outputfile=some_app_structure.xml




# Data Extraction via Database Comparison

To pull the data as XML from postgresql database, and then feed it back into DBSteward for compositing:
## Extract the PostgreSQL XML:
>  psql -A -t -h db.dev -U deployment some_app -c "SELECT database_to_xml(true, false, 'http://dbsteward.org/pgsql8_database_to_xml');" > some_app_pg_data.xml

## Clean the psql column headers out of the head and tail of the file:
>  vi some_app_pg_data.xml

## Your psql database_to_xml() should now look like this:
    <databasename xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://dbsteward.org/pgsql8_database_to_xml" xsi:schemaLocation="http://dbsteward.org/pgsql8_database_to_xml #">
      <schemaname>
        <tablename>
          <row>
            <columnname>
            <columnname>
          </row>
          ...
        </tablename>
      </schemaname>
    </databasename>


## Composite the pg data XML onto your structure:
>  dbsteward --xml=some_app_structure.xml --pgdataxml=some_app_pg_data.xml

## Rename the composite to full.xml:
>  mv some_app_structure_composite.xml some_app_full.xml

## Compare the full definition to the running database:
>  dbsteward --dbhost=db.dev --dbname=some_app --dbuser=nkiraly --dbpassword=lol --dbport=5432 --dbdatadiff=some_app_structure.xml
