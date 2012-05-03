#Extracting Existing Database Structure

What if you have a project and you want to manage database changes with DBSteward, but don't want to redefine your tables?
Well, there is a thing for that!

1. Extract the structure of the database:
`php dbsteward.php --dbschemadump --dbhost=db.dev --dbname=some_app --dbuser=nkiraly --dbpassword=lol --dbport=5432 --outputfile=some_app_structure.xml`

2. Difference the database against the structure to pull existing rows into a DBSteward definition:
`php dbsteward.php --dbschemadump --dbhost=db.dev --dbname=some_app --dbuser=nkiraly --dbpassword=lol --dbport=5432 --dbdiff=some_app_structure.xml --outputfile=cores_scan_full.xml`
