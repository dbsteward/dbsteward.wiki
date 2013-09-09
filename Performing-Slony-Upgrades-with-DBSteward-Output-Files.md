You have generated upgrade files, but how do you upgrade your slony-replicated database with these DBSteward upgrade files?

# Abstract Process
The abstract process for upgrading a slony-replicated database that was installed with DBSteward generated slonik is as follows:

All on the origin database server,

1. Run preamble + stage1.slonik through slonik CLI

2. Run preamble + EXECUTE SCRIPT stage1.sql slonik command through slonik CLI

3. Run stage2.sql through psql CLI

4. Run preamble + stage3.slonik through slonik CLI

5. Run preamble + EXECUTE SCRIPT stage3.sql slonik command through slonik CLI

6. Run stage4.sql through psql CLI

