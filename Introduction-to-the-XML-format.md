The definitive guide to the xml format is always the dbsteward.dtd, which is installed with the application.

However, some examples are always nice.

    <dbsteward>
     <database>
      <host>dbserver.example.com</host>
      <name>test_db</name>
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
* All database objects must be in a schema.  For MySQL, which doesn't support schemas, just put everything in "public" and dbsteward will do the right thing.
* To allow a single definition to work on multiple RDBMS, some elements can take an sqlFormat attribute (such as tableOption), which instructs dbsteward when they are used and when they aren't
