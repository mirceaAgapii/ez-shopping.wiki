# Liquibase

## Why Liquibase
Liquibase is an open-source database schema change management solution that enables you to manage revisions of your database changes easily. Liquibase makes it easy for anyone involved in the application release process to:

* Eliminate errors and delays when releasing databases.
* Deploy and roll back changes for specific versions without needing to know what has already been deployed.
* Deploy database and application changes together so they always stay in sync.

## How it works
In order to implement Liquibase in our project, you need just to add the dependency to the pom.xml file:
<br><img src="img/dep.png"/><br>
Enable it in application.properties file and indicate the path to the change-log file:<br>
<img src="img/liquibase-prop.png"/><br>

Now you just need to create the master file:<br>
<img src="img/cglog.png"/><br>
Here you can specify which database change logs will be executed.

## How to add a new migration
In order to make some changes in the database you should proceed with the following steps:
* create a new changelog file in **"recources/db/migration/cglog_#.xml"**;
* add all necessary queries in XML format and don't forget the rollback;
* include the created changelog file in the master file;
* enjoy 👯  