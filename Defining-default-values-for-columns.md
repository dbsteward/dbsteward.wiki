Column defaults are defined per column:

`<column name="examplecol" type="int" default="4"/>`

It's important to note that the default attribute takes an SQL expression, which means it's possible to use functions or other expressions if the target database has them available, for example:

`<column name="unique_id" type="UUID" default="gen_uuid()"/>`

However, this can be a bit confusing when dealing with text fields.  Since dbsteward does not attempt to analyze the underlying data type, it's up to the human to determine whether or not the value needs to be quoted.  For example:

`<column name="some_text" type="varchar" default="'default text'"/>`

This is required to allow the use of constants in default clauses, without them being ruined by automatic quoting:

`<column name="some_ts" type="timestamp" default="CURRENT_TIMESTAMP"/>`

If dbsteward quoted CURRENT_TIMESTAMP, the definition would not work as intended.  On the surface it seems like dbsteward should be able to determine whether or not to quote, but take the following example:

`<column name="some_text" type="varchar" default="CURRENT_TIMESTAMP"/>`

While the example seems illogical, it's completely valid, and if dbsteward attempted to automatically determine quoting, would be translated incorrectly.