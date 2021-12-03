In order to test this application several steps have to be done before:
### Setup databse
<ul>
 <li>Install PostgreSQL 12</li>
 <li>Create a new user "ez_user" and set the password to "ez_password":<br>
   <ul>
    <li>
     <code>CREATE USER ez_user WITH PASSWORD 'ez_password';
     </code>
   </li>
  </ul>
 </li>

 <li>  Grant user the superuser right: <br>
  <ul>
    <li><code>ALTER USER ez_user WITH SUPERUSER;</code>    </li>
  </ul>
 </li>
 <li> Create a new database:<br> 
  <ul>
   <li>
    <code>CREATE DATABASE ezdb;</code>
   </li>
  </ul>
 </li>
</ul>

### Configure environmental variables
In order to hide some confidential data, the login and password for the database is defined in the environmental variables of the Windows OS.
So before running the project we need to define these variables:
* Variable name:  PSQL_DATASOURCE_USERNAME<br>
  Variable value: ez_user
* Variable name:  PSQL_DATASOURCE_PASSWORD<br>
  Variable value: ez_password
* Variable name:  PSQL_DATASOURCE_URL<br>
  Variable value: jdbc:postgresql://localhost:5432/ezdb

### Set SECRET for Json Web Token generation
In order to generate a JWT we need to define a secret word that will be used as a reference for encoding and decoding tokens. This one is again stored in the environmental variables and is accessed by its the variable name:
* Variable name:  SECRET_ALGORITHM<br>
  Variable value: eatMyShorts (this one can be whatever you want :D)

### Building project


<ul>
<li>Install Maven</li>
<li>Execute the following comand for building the project:
 <ul><li>
  <code>mvn clean install</code>
 </li></ul>
</li>
</ul>

### Run the application

<ul>
<li>Execute the following command for runnig the project: <ul><li>
  <code>mvn spring-boot:run</code>
 </li></ul></li>
</ul>

Now the application can be accessed on [http://localhost:8080](http://localhost:8080)