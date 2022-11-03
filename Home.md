# Introduction
ASP.NET Core MVC Boilerplate is a well-documented application template. It's not just a usual template, it also provides a strong architectural model based on Domain Driven Design, with all the best practices in mind. It is a professional ASP.NET MVC template for building secure, fast, robust and adaptable web applications or sites. It provides the minimum amount of code required on top of the default MVC template provided by Microsoft.

### The main benefits of using this template are:
* Patterns and Practices
* Browser Compatibility and Responsive
* Error Handling
* Dependency Injection
* Repository 
* Serilogger
* Lazy Loading
* File I/O
* Email
* Validation
* Custom Error Pages

## Layer
### Core(Application)
We have implemented a base layer where we implement our generic and least dependent modules.
This layer contains enterprise logic, entities, enums,models, exceptions, helpers. Enterprise logic can be shared across many systems. Note that this layer will never depend on anything else.
We have implemented Custom Exceptions, several Helpers, common Models.
### MVC
This layers contains MVC structure it is dependent on core layer(Application). It also contains Middlewares, logs files, Extensions, Services. 


### NPM Modules
* [Serilog](https://github.com/NeoSOFT-Technologies/front-end-dot-net-core-mvc/wiki)
* [SendGrid](https://github.com/NeoSOFT-Technologies/front-end-dot-net-core-mvc/wiki/Sendgrid)
* [ToastNotification](https://github.com/NeoSOFT-Technologies/front-end-dot-net-core-mvc/wiki/ToastNotification)
* [Rotativa](https://github.com/NeoSOFT-Technologies/front-end-dot-net-core-mvc/wiki)
