## Authentication

Authentication is the process of validating user credentials and authorization is the process of checking privileges for a user to access specific modules in an application.

A simple example of authentication is entering a username and password when you log in to any website. These credentials are verified from the database or any other alternative, if it exists then the user is a valid candidate.

### User Validation

Enter a username and password to log in to **_MVC Boilerplate_**. These credentials are verified from the database, if it exists then the user is a valid candidate.

![Login](https://user-images.githubusercontent.com/87525401/198270903-9378fa79-0d85-4e61-86e7-15a957f0e0d6.PNG)

**_Image below demonstrates validation_**

![loginValidation](https://user-images.githubusercontent.com/87525401/198282423-3dfe9add-e9d3-45c4-808c-95f924650920.PNG)

**If the credentials are correct you will be redirected to the dashboard with a toast message.**

![Dashboard](https://user-images.githubusercontent.com/87525401/199916242-abf9db8c-201c-4c43-93bc-cfb6fd88e66a.png)

**If the credentials are incorrect, it will show the error toast message.**

![errorLogin](https://user-images.githubusercontent.com/87525401/198285014-9517962d-81d4-4d97-86f4-b6dafae2397c.PNG)

**If the user is not registered, it will show the error toast message.**

![NoAccount](https://user-images.githubusercontent.com/87525401/198285944-fef74eb1-81ff-4b5e-8e5c-f40bded83211.PNG)
