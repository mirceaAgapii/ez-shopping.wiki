For the server-client communication, EZ-shopping is using REST Api. <br>
The client application can send HTTP requests like **GET, POST, PATCH, DELETE,** etc. to predefined endpoints in order to perform specific actions.
<br>
EZ-shopping application has several endpoints that are divided in Open Endpoints and Endpoints that require authentication:
<br>
### Open Endpoints
<table>
 <tr>
  <td><h4>Name</h4></td>
  <td><h4>HTTP method</h4></td>
  <td><h4>Endpoint</h4></td>
 </tr>
 <tr>
  <td>Login</td>
  <td>POST</td>
  <td>/api/login</td>
 </tr>
 <tr>
  <td>Refresh token</td>
  <td>GET</td>
  <td>/api/users/token/refresh</td>
 </tr>
 <tr>
  <td>Endpoints required for exchanging data with Spring Admin</td>
  <td>GET</td>
  <td>/actuator/**, /applications/**, /error/**, /instances/**</td>
 </tr>
</table>

### Endpoints that Require Authentication
<table>
 <tr>
  <td><h4>Name</h4></td>
  <td><h4>HTTP method</h4></td>
  <td><h4>Endpoint</h4></td>
  <td><h4>Content</h4></td>
 </tr>
 <tr>
  <td>Get the list of users</td>
  <td>GET</td>
  <td>/api/users</td>
  <td>{}</td>
 </tr>
 <tr>
  <td>Get a specific user</td>
  <td>GET</td>
  <td>/api/users/user</td>
  <td>
  <pre><code>{
    "userid" : "{uuid}" 
}</code></pre>
  </td>
 </tr>
 <tr>
  <td>Delete a specific user</td>
  <td>DELETE</td>
  <td>/api/users/user</td>
  <td>  <pre><code>{
    "userid" : "{uuid}" 
}</code></pre></td>
 </tr>
 <tr>
  <td>Save a user</td>
  <td>POST</td>
  <td>/api/users/save</td>
  <td><pre><code>{
    "username" : "username",
    "password" : "password12345",
    "email" : "test@test.com"
}</code></pre></td>
 </tr>
  <td>Update data for a user</td>
  <td>PATCH</td>
  <td>/api/users/user</td>
  <td><pre><code>{
    "username" : "username",
    "password" : "password12345",
    "email" : "test@test.com"
}</code></pre</td>
</table>