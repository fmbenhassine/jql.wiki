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

#### Using your IDE

All Java IDEs provide a way to add an external tool. The following is an example of how to do it with IntelliJ Idea. Eclipse and Netbeans provides similar wizards.

###### 1. Add the JQL engine as external tool

https://cloud.githubusercontent.com/assets/1210553/17081047/a9fad0b4-5147-11e6-91ba-d53c3e9349e6.png

###### 2. Run the JQL engine

If you have correctly added the JQL engine as external tool, it should appear in the "Tools -> External Tools" menu: 

https://cloud.githubusercontent.com/assets/1210553/17081048/b47f8aca-5147-11e6-99f7-be4931523fb7.png

You can then run it and see the result:

https://cloud.githubusercontent.com/assets/1210553/17081049/c425ad74-5147-11e6-94d7-3281349239c3.png

The generated `jql.db` file will be generated in the root directory of the analysed project. You can change this location by specifying it as a second parameter of the JQL engine.

