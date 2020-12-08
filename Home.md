# Welcome to the MNS wiki!
 how to integrate postgreSQl with 
## INSTALL AND RUN POSTGRESQL ON PC.
my Api Apps we just need to create a file called application.property where you will enter the url link to the data base and the user name and password for authentification. as shown
spring.datasource.url= jdbc:postgresql://localhost:5432/testdb?useSSL=false

spring.datasource.username=postgres
spring.datasource.password=123456789
 The SQL dialect makes Hibernate generate better SQL for the chosen database
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.PostgreSQLDialect

 Disable feature detection by this undocumented parameter.
 Check the org.hibernate.engine.jdbc.internal.JdbcServiceImpl.configure method for more details.
spring.jpa.properties.hibernate.temp.use_jdbc_metadata_defaults = false

 Because detection is disabled you have to set correct dialect by hand.
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQL9Dialect


spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update

After you download and install postgreSql as show


## Preparation of machine to use PostgresSql
1. [Download PostgresSql at] (https://www.postgresql.org/download/)
1. Add the PostgreSql bin directory path to the PATH enviromenttal variable
1. Open the psql command-line too..
1. Run a CREATE DATABASE command to create a database..
1. Connect to the new database using the cmd: \c databaseName.
Run the postgres. script provided in the Media Server installation directory.
1. \i 'path/postgres.sql'
where path is the script file path.
1. Grant privileges to the user that Media Server will connect as.
1. Open the Data Sources (ODBC) program:
	- In the Windows Control Panel, click System and Security.
	- click Administrative Tools
	- after Data Sources(ODBC)
1. In the User DNS tab Add....
	- Create New Data Source dialog box opens.
1. Select the PostgreSQL Unicode driver from the list and click Finish.
1. Complete the data sources information fields:
1. click datasource
1. (Optional) Micro Focus recommends that you select the Use Declare/Fetch check box, to reduce memory use.
1. click page 2
1. Select the bytea as LO check box
1. Click Apply and then ok
1. test the connection
1. if successfull click ok
1. click save
1. click ok
1. You can now configure Media Servers to connect to the db 

## Link for documentations
- Testing your Angular application helps you check that your app is working as you expect [link](https://angular.io/guide/testing)

## How to itegrate PRIMENG in your project
steps
1. Install PrimeNg
```ts
npm install primeng --save
```
1. Install Prime Icon
```ts
npm install primeicons --save
```
1. Install Font Awesome
```ts
npm install font-awesome --save
```
1. Install Angular CDK
```ts
npm install @angular/cdk --save
```
to see any PrimeNg demo Functions [click](https://github.com/idrice24/mns/wiki/HowTos)