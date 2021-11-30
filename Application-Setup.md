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