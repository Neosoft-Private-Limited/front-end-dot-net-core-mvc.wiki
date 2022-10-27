## Authentication

### Description
Authentication is the process of validating user credentials and authorization is the process of checking privileges for a user to access specific modules in an application.

A simple example of authentication is entering a username and password when you log in to any website. These credentials are verified from the database or any other alternative, if it exists then the user is a valid candidate for the next Process-Authorization.

## Register

In **_MVC Boilerplate_** we have a register page. The user can register themselves and log in with the credentials. 

![Register](https://user-images.githubusercontent.com/87525401/198272434-20889160-3aef-47f0-b39a-854c40354aac.PNG)

 _We have validation_

![Validation](https://user-images.githubusercontent.com/87525401/198275225-fcf46bbd-c973-4b15-b82c-3c6647035067.PNG)

Fill in the fields and Register yourself. And you will be redirected to a Login page with the toast message.

![ToastLogin](https://user-images.githubusercontent.com/87525401/198277960-469634e8-564e-412c-9160-51af48411b03.png)

If the user is registering with the same email or username it will show the error toast message.

![ErrorToast](https://user-images.githubusercontent.com/87525401/198279673-612f4328-0fa0-48fe-9842-dec999d1a193.PNG)
