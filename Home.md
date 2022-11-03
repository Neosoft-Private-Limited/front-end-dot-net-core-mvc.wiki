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


### Nuget Packages
* [Serilog.AspNetCore](hhttps://github.com/serilog/serilog-aspnetcore/blob/dev/README.md)
* [SendGrid](https://www.nuget.org/packages/Sendgrid/9.20.0#:~:text=NuGetInstall-Package%20SendGrid%20-Version%209.20.0%20This%20command%20is%20intended,uses%20the%20NuGet%20module%27s%20version%20of%20Install-Package.%20README)
* [Asp.NetCoreHero.ToastNotification](https://www.nuget.org/packages/AspNetCoreHero.ToastNotification/)
* [Rotativa.AspNetCore](https://github.com/webgio/Rotativa.AspNetCore)

https://github.com/serilog/serilog-aspnetcore/blob/dev/README.md
