
### Description

ToastNotification is a Minimal & Elegant Toast Notification Package for ASP.NET Core Web Applications that can be invoked via C#. Compatilble with ASP.NET Core 3.1 and .NET 6.0.

### Features
* 📱 Elegant & Responsive
* 🐣 Global Configuration to Set the Toast Position, Duration.
* 🎸 Easily integration with ASP.NET Core 3.1 and .NET 6.0 Applications.
* 🎃 Support to render custom HTML content within the toasts
* 🐣 Simple and Customizable. Create your own custom toast with your favorite color and icons with ease!
* 📱 Supports AJAX / XHR out of the box.

### Installation
```bash
Install-Package AspNetCoreHero.ToastNotification
```
Or
```bash
dotnet add package AspNetCoreHero.ToastNotification
```
### Notyf
Once the package is installed, open your Startup.cs and add in the following to the ConfigureServices method.
```bash
services.AddNotyf(config=> { config.DurationInSeconds = 10;config.IsDismissable = true;config.Position = NotyfPosition.BottomRight; });
```
### From v1.1.0 - AJAX is fully supported
To enable toast notification while working with AJAX Requests, you will have to add the middleware into the Service Container. Open up Startup.cs and add the following line of code under the Configure method.
```bash
app.UseNotyf();
```