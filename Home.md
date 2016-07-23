# About JQL

JQL (Java Query Language) makes it possible to query Java source code with SQL. This allows you to answer questions like:

* Is there any class that has no unit tests?
* What is the longest class name?
* Is there an interface with more than 20 methods?

This repository provides a static analysis tool that gives you precious insights on your code base in order to improve its quality.

# How does it work?

JQL engine creates a relational database from a Java code base. Once you have created the relational database, you can
query it with standard SQL. The relational model has been designed to be intuitive, natural and easy to understand and query:

### Entities:

![EDiagram](https://raw.githubusercontent.com/benas/jql/master/jql-ed.png)

### Relations:

![RDiagram](https://raw.githubusercontent.com/benas/jql/master/jql-rd.png)

### Examples of queries:

###### Find interfaces with more than 20 methods

```sql
SELECT i.NAME as name, COUNT(m.ID) as nbMethods
FROM INTERFACE i, METHOD m
WHERE m.TYPE_ID = i.ID GROUP BY i.ID HAVING COUNT(m.ID) > 20;
```

###### Find classes with more than 5 constructors

```sql
SELECT c.NAME as name, COUNT(c.ID) as nbConstructors
FROM CLASS c, CONSTRUCTOR co
WHERE co.TYPE_ID = c.ID GROUP BY c.NAME HAVING COUNT(c.ID) > 5;
```

###### Find methods with more than 5 parameters

```sql
SELECT t.NAME as typeName, m.NAME as methodName, COUNT(m.ID) as nbParams
FROM TYPE t, METHOD m, PARAMETER p
WHERE p.METHOD_ID = m.ID and m.TYPE_ID = t.ID
GROUP BY m.ID HAVING COUNT(m.ID) > 5;
```

###### Find the top 10 longest class names:

```sql
SELECT name, LENGTH(name) as length from CLASS ORDER BY length DESC LIMIT 10;
```