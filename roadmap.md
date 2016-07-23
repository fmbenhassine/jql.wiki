# TODOs and Open questions

1. Should full qualified package name be added in type?
This will avoid a join with Compilation_Unit when aggregating on package (the average number of classes by package for instance). After all, this is a [reporting database](http://martinfowler.com/bliki/ReportingDatabase.html), no problem if it's not in 3rd normal form :smile: 
2. Does a "PACKAGE" table makes sense?
3. What about method return types and thrown exceptions?
4. How to design other relations? Think of:
 * "OVERRIDES": allows to determine if a method is overridden in a subtype
 * "OVERLOADS": allows to determine if a method is overloaded
 * "ANNOTATED_WITH": allows queries like "how many classes are annotated with more than 10 annotations?" This is for http://annotatiomania.com/ :wink: 
 * Any other meaningful relations?