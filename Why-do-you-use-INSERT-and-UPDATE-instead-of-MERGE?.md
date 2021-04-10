Two reasons.
* Most importantly, this project intentionally uses simple syntax whenever possible to make the code approachable.
* But also, because this:
https://www.mssqltips.com/sqlservertip/3074/use-caution-with-sql-servers-merge-statement/
  * And if that link breaks, then in short, the meat of that post is a long list of TERRIFYING BUGS that "have ever" and sometimes "still do" afflict MERGE.

So I have gone to the effort of making an SCD updater that doesn't use MERGE, so you didn't have to.

If you still REALLY want to use MERGE to maintain your data warehouse's dimensions, I'm sure your search engine of choice can help you.