The definitive guide to the xml format is always the dbsteward.dtd, which is installed with the application.

However, some examples are always nice.

    <dbsteward>
     <database>
      <role>
       <application>db_app</application>
       <owner>root</owner>
       <replication>replication</replication>
       <readonly>readonly</readonly>
      </role>
      <schema name="public" owner="ROLE_OWNER">
       <table name="test_table" primaryKey="id" owner="ROLE_OWNER">
        <tableOption sqlFormat="mysql5" name="engine" value="InnoDB"/>
        <column name="id" type="int auto_increment" null="false"/>
        <column name="description" type="varchar(255)" null="false"/>
       </table>
      </schema>
     </database>
    </dbsteward>

This is pretty self-explanatory, and basic in nature.  A few things to note:
* Definition of all roles is required, even if they're not used
* All database objects must be in a schema.  For MySQL, which has a mixed approach to schemas, put your tables in schema "public" and DBSteward will do the right thing, unless your are defining more than one MySQL database in your XML files, which would be delineated by schema in the XML.
* To allow a single definition to work on multiple RDBMS, some definition elements can specify a sqlFormat attribute (such as tableOption), which instructs DBSteward when they are used and when they aren't
