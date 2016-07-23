# Database

Need for a one file database for these reasons:

* no need to setup a server in order to query code
* easy to integrate with build process (just one file created in target directory)

Candidates for SQL:

* Firebase: http://www.firebirdsql.org/en/documentation/
* Sqlite: https://www.sqlite.org/

Candidates for NoSQL:

* OrientDB: http://orientdb.com/docs/2.0/orientdb.wiki/Paginated-Local-Storage.html
* MapDB: https://github.com/jankotek/mapdb/
* ChronicleMap: https://github.com/OpenHFT/Chronicle-Map

# Maven plugin

Essential component to integrate the tool in the build/reporting process. Usually, the default phase is "site"

# Shell

Depends on the model (SQL, NoSql), should provide an command line interface to query the database.

For sqlite3: 
 * Sqlite tools: https://www.sqlite.org/download.html
 * Sqlite browser: http://sqlitebrowser.org/
 * IntelliJ/Eclipse/Netbeans integrated datasource explorer

The JQL shell should be based on a CLI framework:

* apache felix shell & shell tui
* clamshell
* spring shell
* crash
* jboss forge
* https://github.com/aeshell/aesh
* https://github.com/airlift/airline