You have generated DBSteward definition files with --generateslonik and slonyId sanity has been confirmed. How do you install slony on your database?

# Abstract Process
The abstract process for installing slony replication on a DBSteward-generated database with DBSteward generated slonik is as follows:

All on the origin database server and all replicas,

1. Run _build.sql through psql CLI


All on the origin database server,

1. Run preamble + paths.slonik through slonik CLI to set your slony node paths

2. Run preamble + create.slonik through slonik CLI to create the replication set

4. Run preamble + subscribe_node_N.slonik through slonik CLI to subscribe a slony node to the replication set

5. Do subscribe_node_N.slonik step for each subscriber node

