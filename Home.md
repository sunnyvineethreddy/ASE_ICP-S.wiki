                                      !!!!Advanced Software Engineering ICP 6!!!!

Name: Vineeth Reddy Kottam

Class Id: 15

LabId: 7-1

Mail-id: vkpcw@mail.umkc.edu

Professor: Yug Yung Lee

**Code snippets:**

**Login Page:**

Login page with username and password fields. We will get success alert if we login successfully.

`<ion-content>
          <div align="center">           
			 username<input type="text" name="username" id="username" placeholder="Enter Username">
			 password<input type="password" name="password" placeholder="Enter Password">
			 <button onclick="welcomeFunction()"> Login </button>
          </div>
          </ion-content>`

**Registration Page:**

Before logging in the user should register by giving username, enter firstname, enter lastname, 
 enter password, Re-enter password and Register button.
`<ion-content>
 
	Username <input type="text" name="name" placeholder="enter UserName">
	First name <input type="text" name="firstName" placeholder="enter FirstName">
	Lastname <input type="text" name="lastName" placeholder="enter LasName">
	Password <input type="password" name="password" placeholder="Enter Password">
	Confirm password <input type="password" name="password" placeholder="Re-enter Password">
    <a href="http://localhost:8100/index.html"><input type="button" value="Register"></a>
 
  </ion-content>`
Screenshots:

Registration Page:

Before logging in the user should register by giving username, firstname, lastname, password, Confirm password and Register button.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP6/DocumentationICP6/RegisterPage.png)

Login Page:

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP6/DocumentationICP6/Successful%20Login.png)