## Description
**Exception handling** is one of the most important part of any application that needs to addressed and implemented properly. Exceptions are mainly means for the run time errors which occur during the execution time of the application. So, if this type of error is not properly handled, then the application will be terminated.

**The Global Exception Handler** is a type of workflow designed to determine the project’s behavior when encountering an execution error. The benefit of implementing global exception handling is that you need to implement in at one place. Any exception occurs in your application will be handled, even when you add new controllers or new methods.

When an error occurs during a page request in our application then GlobalExceptionHandler catches the error and shows the error pages respective to errors
## Code Snippet
**Custom Global Exception Handling Middleware** is a piece of code that can be configured as a middleware in the ASP.NET Core pipeline which contains our custom error handling logics. There are a variety of exceptions that can be caught by this pipeline. This when configured in the the Program.cs class adds a middleware to the pipeline of the application that will catch any exceptions in and out of the application.

So, we need to configure _UseCustomExceptionHandler_ inside Program.cs file.

```bash
app.UseCustomExceptionHandler();
```

Now create a MiddlewareExtensions file inside the Middlerware folder of MVC to add this middleware to the application pipeline as below,

```bash 
namespace MVC.Boilerplate.Middleware
{
    public static class MiddlewareExtensions
    {
        public static IApplicationBuilder UseCustomExceptionHandler(this IApplicationBuilder builder)
        {
            return builder.UseMiddleware<ExceptionHandlerMiddleware>();
        }
    }
} 
```

let’s also create a Global Exception Handling Middleware. Create a new class and name it ExceptionHandlerMiddleware.cs inside the Middleware folder of MVC as below,

In this class we are checking exceptions and converting those exceptions into their respective status code and calling our Error Controller page whick takes status code as parameter and shows respective error page to user

```bash
using MVC.Boilerplate.Application.Exceptions;
using System.Net;

namespace MVC.Boilerplate.Middleware
{
    public class ExceptionHandlerMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly ILogger _logger;

        public ExceptionHandlerMiddleware(RequestDelegate next, ILogger<ExceptionHandlerMiddleware> logger)
        {
            _next = next; _logger = logger;
        }

        public async Task Invoke(HttpContext context)
        {
            try
            {
                await _next(context);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "", null);
                var message = ConvertException(context, ex);
                context.Response.Redirect("/ErrorHandler/"+ message);
            }
        }

        private int ConvertException(HttpContext context, Exception exception)
        {
            HttpStatusCode httpStatusCode = HttpStatusCode.InternalServerError;

            context.Response.ContentType = "application/json";

            var result = string.Empty;

            switch (exception)
            {
                case ValidationException validationException:
                    httpStatusCode = HttpStatusCode.BadRequest;
                    break;
                case BadRequestException badRequestException:
                    httpStatusCode = HttpStatusCode.BadRequest;
                    break;
                case NotFoundException notFoundException:
                    httpStatusCode = HttpStatusCode.NotFound;
                    break;
                case NotImplementedException appexception:
                    httpStatusCode = HttpStatusCode.NotImplemented;
                    break;
                case UnauthorizedAccessException unAuthException:
                    httpStatusCode = HttpStatusCode.Unauthorized;
                    break;
                case AuthenticationException authenticationException:
                    httpStatusCode = HttpStatusCode.ServiceUnavailable;
                    break;
                case Exception ex:
                    httpStatusCode = HttpStatusCode.InternalServerError;
                    break;
            }
            return (int)httpStatusCode;
        }

       
    }
}
```
### Code snippet of Error controller

```bash
public class ErrorController : Controller
    {
        private readonly ILogger _logger;
        public ErrorController(ILogger<ErrorController> logger)
        {
            _logger = logger;
        }
        [Route("ErrorHandler/{statusCode}")]
        public IActionResult HttpStatusCodeHandler(int statusCode)
        {
            _logger.LogInformation("HttpStatusCode action method initiated");
            var statusCodeResult = HttpContext.Response.StatusCode;
            switch (statusCode)
            {
                case 401:
                    return RedirectToAction("Error401");
                    break;
                case 404:
                    return RedirectToAction("Error404");
                    break;
                case 500:
                    return RedirectToAction("Error500");
                    break;
                case 503:
                    return RedirectToAction("Error503");
                    break;
            }
            return View("Default");
        }
}
```

We have some navigation links to showcase the GlobalExceptionHandler when we click on those links we are raising some exceptions and exception handler catches those exceptions and shows respective error pages.

Let's run the application and throw some exceptions and see the error pages displayed

### Steps-
* Click on Global Error Handler from navigation menu
* Click on any error link

![erropage nav](https://user-images.githubusercontent.com/92291258/198273258-5faf1d4e-bdbc-48e3-8333-cb266d65cdc5.png)

![error page](https://user-images.githubusercontent.com/92291258/198273285-43ed958f-a88b-4353-a929-7f10b5ad47ec.png)