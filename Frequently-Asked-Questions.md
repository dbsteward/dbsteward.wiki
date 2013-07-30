There can be nuances to working with DBSteward for the purpose of generating or differencing a database. Here are common ones to keep you moving in your development efforts when using DBSteward:

***

> Why are views always dropped and re-added?

**SQL server implementations expand SELECT * .. and implicitly use column types when creating view definitions from query expressions. Rebuilding these views ensures the types and column lists in a view will be consistent with the dependent tables providing the data.**

***

> Where are my slonik files? Why aren't my slony settings being honored?

**slony slonik configuration files are not output during structure defiinition or diffing unless you use the --generateslonik flag.**

***

> Do I just pick a slonyId? What's the rhyme or reason with slonyId's?

**slonyIds can be completely arbitrary, but are recommended to be allocated in segments. Example: IDs 100-199 are reserved for user tables, IDs 200-299 are for forum relationships and post data, IDs 500-599 for form full text search tables, ad nausea**
