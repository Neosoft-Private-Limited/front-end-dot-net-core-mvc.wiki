# Description

ToastNotification is a Minimal & Elegant Toast Notification Package for ASP.NET Core Web Applications that can be invoked via C#. Compatilble with ASP.NET Core 3.1 and .NET 6.0.

# Features

* Elegant & Responsive
* Global Configuration to Set the Toast Position, Duration.
* Easily integration with ASP.NET Core 3.1 and .NET 6.0 Applications.
* Support to render custom HTML content within the toasts
* Simple and Customizable. Create your own custom toast with your favorite color and icons with ease!
* Supports AJAX / XHR out of the box.

# Installation

`Install-Package AspNetCoreHero.ToastNotification`

Or

`dotnet add package AspNetCoreHero.ToastNotification`

# Types of notifications

Following are few types of toast notification

## 1.Success

```bash
_notifyService.Success("This is a Success Notification");
```
## 2.Error

```bash
_notifyService.Error("This is an Error Notification");
```
## 3.Warning

```bash
_notifyService.Warning("This is a Warning Notification");
```

## 4.Information

```bash
_notifyService.Information("This is an Information Notification");
```