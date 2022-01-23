## Scenario 1
### Registration page: Register a new user with valid data
1. Starting from the Login page, user clicks on the Register button;
2. User is asked to enter valid data in registration form and clicks on Register button;
3. The data is sent to the server for validation;
4. If data is validated succesfuly, the user is redirected to the Login screen, where he can use his credential to access the application;
5. A confirmation email is sent to the email address provided at registration;

## Scenario 2
### Registration page: Register a new user with invalid or existing data
1. Starting from the Login page, user clicks on the Register button;
2. User enters credential of an already registered user and clicks on Register button;
3. A pop-up is shown that tells: "User is already in database";
4. User is not able to register untill he provides valid data;

## Scenario 3
### Login page: Login using valid credentials
1. Starting from the Login page, user has to enter a valid username and password;
2. Then he clicks on Login button;
3. A request is sent to the server, where the credentials are validated;
4. The server returns the access token and the user is redirected to the Main page;

## Scenario 4
### Login page: Login using invalid credentials
1. Starting from the Login page, user enters invalid username and password;
2. A request is sent to the server to validate the credentials;
3. A pop-up is shown that tells: "User _username_ wasn't found";

## Scenario 5
### Change password: user provides a valid password
1. On the Main page, user clicks on the Account link;
2. User is redirected to the Account page;
3. User enters current valid password in the "Old password" field;
4. User enters a new password in the "New password" field;
5. User enters the same new password in the "Re-enter password" field;
6. Confirm button is enabled and user clicks it;
7. A request is sent to the server to check if password corensponds to the current user;
8. Password is changed, a pop-up is shown which tells that: "Password successfuly updated";

## Scenario 6
### Change password: user provides an invalid password
1. On the Main page, user clicks on the Account link;
2. User is redirected to the Account page;
3. User enters an invalid password in the "Old password" field;
4. User enters a new password in the "New password" field;
5. User enters the same new password in the "Re-enter password" field;
6. Confirm button is enabled and user clicks it;
7. A request is sent to the server to check if password corensponds to the current user;
8. Password doesn't pass the validation and a pop-up is shown which tells that: "Wrong password";