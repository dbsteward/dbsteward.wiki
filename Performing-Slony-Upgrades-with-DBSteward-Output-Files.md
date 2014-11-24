You have generated upgrade files, but how do you upgrade your slony-replicated database with these DBSteward upgrade files?

# Abstract Process
The process for upgrading a slony-replicated database that was installed with DBSteward generated slonik originally, is as follows:

On the origin database server, for each replication set,

1. Run preamble + stage1.slonik with slonik CLI

2. Run preamble + EXECUTE SCRIPT stage1.sql slonik command with slonik CLI

3. Run stage2.sql on the database with psql CLI

4. Run preamble + stage3.slonik with slonik CLI

5. Run preamble + EXECUTE SCRIPT stage3.sql slonik command with slonik CLI

6. Run stage4.sql on the database with psql CLI

