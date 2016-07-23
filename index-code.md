There are two ways to create a relational database from a Java code base:

#### Using maven

Run the following command in the root folder of the project you want to analyse:

```
mvn io.github.benas:jql-maven-plugin:index
```

This will create a file named `jql.db` in the `target` directory that you can
query with your favorite SQL client or the provided [JQL shell](https://github.com/benas/jql/wiki/query-code#using-jql-shell).

#### Using java

Run the following command:

```
java -jar jql-core-{latest-version}.jar /path/to/project/to/analyse /path/to/database/directory
```