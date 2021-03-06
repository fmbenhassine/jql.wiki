# Open questions

### In general 

1. What about the ability to query the database with JPQL? Just create a JPA model and it's done :smile:
2. What about adding the ability to use a NoSQL model (Think of JSON documents, [document query language](https://docs.mongodb.com/manual/tutorial/query-documents/) and [aggregation pipeline](https://docs.mongodb.com/manual/core/aggregation-pipeline/))
3. Incremental indexing: what about a VCS commit hook that reindexes only the changes to the database (and not the entire code base)

### About the relational model

Note: The generated database is after all a [reporting database](http://martinfowler.com/bliki/ReportingDatabase.html), so no problem if it's not in 3rd normal form :smile:
 
1. Should fully qualified package name be added in table `TYPE`? This will avoid a join with Compilation_Unit when aggregating on package (the average number of classes by package for instance).
2. What about adding a column NB_METHODS in TYPE, NB_FIELDS in CLASS and NB_PARAMETERS in METHOD ? This will avoid joins to calculate them (and the information is available at indexing time). After all, it is a reporting database, so no problem if it contains [computed columns](http://stackoverflow.com/a/4708560)
3. Does a "PACKAGE" table makes sense? Would this be redundant with COMPILATION_UNIT.PACKAGE_NAME ?
4. What about method return types and thrown exceptions?
5. How to design other relations? Think of:
 * "OVERRIDES": allows to determine if a method is overridden in a subtype
 * "OVERLOADS": allows to determine if a method is overloaded
 * "ANNOTATED_WITH": allows queries like "how many classes are annotated with more than 10 annotations?" This is for [annotatiomania™](https://dzone.com/articles/annotatiomania™-or-why-did) :wink: 
 * Any other meaningful relations?

# Open ideas

JQL relies on an external library (JavaParser) to create the AST and transform it into a relational database. JQL could be implemented as an IDE plugin, in which case it could use the IDE capability to parse code and provide the AST. For IntelliJ IDEA, see the following resources:

* https://intellij-support.jetbrains.com/hc/en-us/community/posts/206767425-How-to-get-an-Abstract-Syntax-Tree-from-IntelliJ-IDEA
* http://www.jetbrains.org/intellij/sdk/docs/basics/psi_cookbook.html
* http://www.jetbrains.org/intellij/sdk/docs/basics/architectural_overview.html (see PSI files)