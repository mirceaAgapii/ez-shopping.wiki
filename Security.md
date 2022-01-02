EZ-shopping application is built using Spring Security and JWT(JSON Web Token) to guarantee that only authorized users with predefined roles will be able to get access to information from the database.

At the moment we have just two user roles defined:
* ADMINISTRATOR
* CLIENT

### How it works:

<img src="img/security.png">

## On the client-side

In order to authenticate a user the Login component was developed:
<br>
<img src="img/login_page.png">
<br>
The user has to provide a valid username and password. In case the user isn't registered, he can do it by pressing the Register button.<br>
<br>
After filling the login form with necessary data, a POST request to the login endpoint is sent:
<img src="img/login_req.png">
<br>
After successful authentication, the client receives the access and refresh tokens. In order to make sure that all requests sent after authentication will have the access token assigned, even after a page refresh, we need to store it in a safe place. For this application was decided to use Web storage(local storage) that will keep the:
* Access token
* Refresh token
* User ID
<img src="img/local_storage.png">

### User rights
For the moment on the client side I plan to have the following user roles:
* ADMINISTRATOR - has access to all components of the app(including the Admin page);
* SUPERVISOR - has access to all components of the app(except the Admin page);
* CLIENT- can access all features related to viewing account, checkout, checking articles, creating shopping lists;
* PRICE_CHECK - a special mode that will be used on PCs in store, where customers can check the price and info of an article if they don't have an application on their smartphones;