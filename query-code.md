Once you have indexed your Java code in a relational format, you can query it with plain SQL:

#### Using a SQL client

Open the `jql.db` file with your favorite SQL client and start writing queries. For example, you can use [Sqlite tools](https://www.sqlite.org/download.html) or [Sqlite browser](http://sqlitebrowser.org/).

#### Using JQL Shell

JQL shell is a command line tool that allows you to write queries against the generated database.

You can start it as follows:

```
java -jar /path/to/jql-shell-{latest-version}.jar /path/to/jql.db
```