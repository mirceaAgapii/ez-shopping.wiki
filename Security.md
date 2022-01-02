EZ-shopping application is built using Spring Security and JWT(JSON Web Token) to guarantee that only authorized users with predefined roles will be able to get access to information from the database.

At the moment we have just two user roles defined:
* ADMINISTRATOR
* CLIENT

### How it works:

<img src="img/security.png">

## On the client-side
After successful authentication, the client receives the access and refresh tokens. In order to make sure that all requests sent after authentication will have the access token assigned, even after a page refresh, we need to store it in a safe place. For this application was decided to use Web storage(local storage) that will keep the:
* Access token
* Refresh token
* User ID