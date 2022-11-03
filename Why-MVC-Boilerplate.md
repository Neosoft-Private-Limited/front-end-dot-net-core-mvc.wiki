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



## Layers
### Common
We have implemented a base layer where we implement our generic and least dependent modules.
This layer contains enterprise logic, entities, enums,models, exceptions, helpers. Enterprise logic can be shared across many systems. Note that this layer will never depend on anything else.
We have implemented Custom Exceptions, several Helpers, common Models.
### MVC
This layer contains an MVC structure it is dependent on the common layer. It also includes Middlewares, logs files, Extensions, Services. 


## External Resources

* [Serilog.AspNetCore](https://github.com/serilog/serilog-aspnetcore/blob/dev/README.md)
* [SendGrid](https://www.twilio.com/blog/send-emails-using-the-sendgrid-api-with-dotnetnet-6-and-csharp)
* [DataTables](https://datatables.net/manual/installation)
* [Asp.NetCoreHero.ToastNotification](https://github.com/aspnetcorehero/ToastNotification/blob/master/README.md)
* [Rotativa.AspNetCore](https://github.com/webgio/Rotativa.AspNetCore/blob/master/README.md)
* [Bootstrap](https://getbootstrap.com/docs/5.2/getting-started/introduction/)
* [jQuery](https://api.jquery.com/)
* [jQuery-Validation](https://www.javatpoint.com/jquery-validation)