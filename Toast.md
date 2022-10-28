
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
Next, open up your _Layout.cshml file and add in the following

```bash
@await Component.InvokeAsync("Notyf")
```
Let's add the Constructor Injection. Add the following in your controllers / razor classes to invoke the toast notifications as required.
```bash
public INotyfService _notifyService { get; }
public HomeController( INotyfService notifyService)
{
    _notifyService = notifyService;
}
```
Once the Injection is done, you can call the toast notification as you need. Currently 5 Types are supported.

### Success
```bash
_notifyService.Success("This is a Success Notification");
```
### Error
```bash
_notifyService.Error("This is an Error Notification");
```
### Warning
```bash
_notifyService.Warning("This is a Warning Notification");
```
### Information
```bash
_notifyService.Information("This is an Information Notification");
```
Set Toast Duration
By default, the toast gets dismissed in 5 seconds. You can set the duration(in seconds) after which the toast will be dismissed.

_notifyService.Success("This toast will be dismissed in 10 seconds.",10);
Custom
As the previous 4 Modes are very static in terms of color and icon, I have added a 5th type that let's you customize everything.

_notifyService.Custom("Custom Notification - closes in 5 seconds.", 5, "whitesmoke", "fa fa-gear");
_notifyService.Custom("Custom Notification - closes in 5 seconds.", 10, "#135224", "fa fa-gear");
            
Here, you add the class of the icon as required. Font Awesome icons are supported by default. You would just have to pass the icon class name. The color of the text and icon is automatically set based on the color of the notification. Supports HEXR Color Codes too!

Demo - Notyf
A Demo Implementation using ASP.NET Core MVC can be found here - https://github.com/aspnetcorehero/ToastNotification/tree/master/ToastNotification.Notyf

Toastify-Js
Usage
Once the package is installed, open your Startup.cs and add in the following to the ConfigureServices method.

services.AddToastify(config=> { config.DurationInSeconds = 1000; config.Position = Position.Right; config.Gravity = Gravity.Bottom; });
Available Positions are Right and Left. Available Gravity is Top and Bottom

More settings will be added in the upcoming releases

Next, open up your _Layout.cshml file and add in the following

 @await Component.InvokeAsync("Toastify")
Make sure that you add this line after loading jquery. It is usually ideal to place this code below the essential scripts and above the @await RenderSectionAsync("Scripts", required: false) line.

Let's add the Constructor Injection. Add the following in your controllers / razor classes to invoke the toast notifications as required.

public IToastifyService _notifyService { get; }
public HomeController( IToastifyService notifyService)
{
    _notifyService = notifyService;
}
