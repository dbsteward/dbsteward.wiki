#Extracting Existing Database Structure

What if you have a project and you want to manage database changes with DBSteward, but don't want to redefine your tables?
Well, there is a thing for that!

1. Extract the structure of the database:
`php dbsteward.php --dbschemadump --dbhost=db.dev --dbname=some_app --dbuser=nkiraly --dbpassword=lol --dbport=5432 --outputfile=some_app_structure.xml`

2. Pull the data as XML from postgresql database, and then feed it back into DBSteward for compositing:
`psql -h db.dev -U deployment some_app -c "SELECT database_to_xml(true, false, 'http://dbsteward.org/pgsql8_database_to_xml');" > some_app_pg_data.xml`

3. Clean the psql column headers out of the head and tail of the file:
`vi some_app_pg_data.xml`

4. Composite the pg data XML onto your structure:
`php dbsteward.php --xml=some_app_structure.xml --pgdataxml=some_app_pg_data.xml`

5. Rename the composite to full.xml:
`mv some_app_structure_composite.xml some_app_full.xml`

6. Compare the full definition to the running database:
`php dbsteward.php --dbschemadump --dbhost=db.dev --dbname=some_app --dbuser=nkiraly --dbpassword=lol --dbport=5432 --dbdatadiff=some_app_structure.xml --outputfile=cores_scan_full.xml`
