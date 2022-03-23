# Scenario 1
<table>
 <thead>
  <td>Name</td>
  <td>Step</td>
  <td>Starting from</td>
  <td>Result</td>
 </thead>
 <tbody>
   
  <tr>
   <td rowspan=5>Registration page: Register a new user with valid data</td>
   <td>Starting from the Login page: <a href="http://localhost:4200">http://localhost:4200</a>, user clicks on the Register button;</td>
   <td><img src="img/login_page_test.png"></td>
   <td><img src="img/register.png"></td>
  </tr>  
  <tr>
   <td>User is asked to enter valid data in registration form and clicks on Register button;</td>
   <td><img src="img/register_completead.png"></td>
   <td></td>
  </tr>  
  <tr>
   <td>The data is sent to the server for validation;</td>
   <td></td>
   <td></td>
  </tr>  
  <tr>
   <td>If data is validated succesfuly, the user is redirected to the Login screen, where he can use his credential to access the application;</td>
   <td></td>
   <td><img src="img/login_page.png"></td>
  </tr>  
  <tr>
   <td>A confirmation email is sent to the email address provided at registration;</td>
   <td></td>
   <td><img src="img/email.png"></td>
  </tr>  
 </tbody>
</table>

# Scenario 2
<table>
 <thead>
  <td>Name</td>
  <td>Step</td>
  <td>Starting from</td>
  <td>Result</td>
 </thead>
 <tbody>
   
  <tr>
   <td rowspan=4>Registration page: Register a new user with invalid or existing data</td>
   <td>Starting from the Login page: <a href="http://localhost:4200">http://localhost:4200</a>, user clicks on the Register button;</td>
   <td><img src="img/login_page_test.png"></td>
   <td><img src="img/register.png"></td>
  </tr>  
  <tr>
   <td>User is asked to enter invalid data in registration form and clicks on Register button;</td>
   <td><img src="img/register_completead.png"></td>
   <td></td>
  </tr>  
  <tr>
   <td>A pop-up is shown that tells: "User is already in database";</td>
   <td></td>
   <td><img src="img/not_in_db.png"></td>
  </tr>  
  <tr>
   <td>User is not able to register untill he provides valid data;</td>
   <td></td>
   <td></td>
  </tr>  
 </tbody>
</table>


# Scenario 3
<table>
 <thead>
  <td>Name</td>
  <td>Step</td>
  <td>Starting from</td>
  <td>Result</td>
 </thead>
 <tbody>
   
  <tr>
   <td rowspan=4>Login page: Login using valid credentials</td>
   <td>Starting from the Login page, user has to enter a valid username and password;</td>
   <td><img src="img/login_page.png"></td>
   <td><img src="img/login_page_comp.png"></td>
  </tr>  
  <tr>
   <td>Then he clicks on Login button;</td>
   <td></td>
   <td></td>
  </tr>  
  <tr>
   <td>A request is sent to the server, where the credentials are validated;</td>
   <td></td>
   <td></td>
  </tr>  
  <tr>
   <td>The server returns the access token and the user is redirected to the Main page;</td>
   <td></td>
   <td><img src="img/main.png"><img src="img/token.png"></td>
  </tr>  
 </tbody>
</table>

# Scenario 4
<table>
 <thead>
  <td>Name</td>
  <td>Step</td>
  <td>Starting from</td>
  <td>Result</td>
 </thead>
 <tbody>
   
  <tr>
   <td rowspan=3>Login page: Login using invalid credentials</td>
   <td>Starting from the Login page, user enters invalid username and password;</td>
   <td><img src="img/login_page.png"></td>
   <td><img src="img/wrong_user_login.png"></td>
  </tr>  
  <tr>
   <td>A request is sent to the server to validate the credentials;</td>
   <td></td>
   <td></td>
  </tr>  
  <tr>
   <td>A pop-up is shown that tells: "User username wasn't found";</td>
   <td></td>
   <td><img src="img/wrong_user.png"></td>
  </tr>  
 </tbody>
</table>


# Scenario 5
<table>
 <thead>
  <td>Name</td>
  <td>Step</td>
  <td>Starting from</td>
  <td>Result</td>
 </thead>
 <tbody>
   
  <tr>
   <td rowspan=5>Change password: user provides a valid password</td>
   <td>On the Main page, user clicks on the Account link;</td>
   <td><img src="img/main_acc.png"></td>
   <td></td>
  </tr>  
  <tr>
   <td>User is redirected to the Account page;</td>
   <td></td>
   <td><img src="img/acc_comp.png"></td>
  </tr>  
  <tr>
   <td>User enters current valid password in the "Old password" field;<br>
       User enters a new password in the "New password" field;<br>
       User enters the same new password in the "Re-enter password" field;<br>
       Confirm button is enabled and user clicks it;</td>
   <td></td>
   <td><img src="img/acc_clean.png"></td>
  </tr>  
  <tr>
   <td>A request is sent to the server to check if password corensponds to the current user;</td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td>Password is changed, a pop-up is shown which tells that: "Password successfuly updated";</td>
   <td></td>
   <td><img src="img/pass_c_succ.png"></td>
  </tr>
 </tbody>
</table>

# Scenario 6
<table>
 <thead>
  <td>Name</td>
  <td>Step</td>
  <td>Starting from</td>
  <td>Result</td>
 </thead>
 <tbody>
   
  <tr>
   <td rowspan=5>Change password: user provides an invalid password</td>
   <td>On the Main page, user clicks on the Account link;</td>
   <td><img src="img/main_acc.png"></td>
   <td></td>
  </tr>  
  <tr>
   <td>User is redirected to the Account page;</td>
   <td></td>
   <td><img src="img/acc_comp.png"></td>
  </tr>  
  <tr>
   <td>User enters current valid password in the "Old password" field;<br>
       User enters a new password in the "New password" field;<br>
       User enters the same new password in the "Re-enter password" field;<br>
       Confirm button is enabled and user clicks it;</td>
   <td></td>
   <td><img src="img/acc_clean.png"></td>
  </tr>  
  <tr>
   <td>A request is sent to the server to check if password corensponds to the current user;</td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td>Password doesn't pass the validation and a pop-up is shown which tells that: "Wrong password";</td>
   <td></td>
   <td><img src="img/pass_wrong.png"></td>
  </tr>
 </tbody>
</table>