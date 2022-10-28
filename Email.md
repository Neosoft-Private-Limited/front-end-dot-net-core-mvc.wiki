
### Description

It’s a best practice to confirm the email of a newly registered event. So, admin should get an email notification whenever an event would be created. To use email service, here we will use **SendGrid** email service. SendGrid is a cloud-based SMTP provider that allows you to send email without having to maintain email servers, and it is easy to host using Microsoft Azure cloud as well. 

### NuGet Packages
We need to install **SendGrid** package from NuGet Package Manager.

### Code Snippet

appsettings.json file has specified the values for the _FromAddress_, the _ApiKey_, and the _FromName_ as key-value pairs.

```bash
 "EmailSettings": {
    "FromAddress": "", //Sender's Email Address
    "ApiKey": "", //ApiKey
    "FromName": "" //Sender's Name
  },
```

Now, create model classes for _Email_ and _EmailSettings_ at location Core/ProjectName.Application/EmailHelper as below,

```bash
public class Email
    {
        public string To { get; set; }
        public string Subject { get; set; }
        public string Body { get; set; }
    }
```

```bash
public class EmailSettings
    {
        public string ApiKey { get; set; }
        public string FromAddress { get; set; }
        public string FromName { get; set; }
    }
```

Then create an interface named _IEmailService_ at location Core/ProjectName.Application/EmailHelper as below,

```bash
public interface IEmailService
    {
        Task<bool> SendEmail(Email email);
    }
``` 

Create a service class named _EmailService_ at location Core/ProjectName.Application/EmailHelper to implement _IEmailService_ interface

```bash
public class EmailService : IEmailService
    {
        public EmailSettings _emailSettings { get; }
        public ILogger<EmailService> _logger { get; }

        public EmailService(IOptions<EmailSettings> mailSettings, ILogger<EmailService> logger)
        {
            _emailSettings = mailSettings.Value;
            _logger = logger;
        }

        public async Task<bool> SendEmail(Email email)
        {
            var client = new SendGridClient(_emailSettings.ApiKey);

            var subject = email.Subject;
            var to = new EmailAddress(email.To);
            var emailBody = email.Body;

            var from = new EmailAddress
            {
                Email = _emailSettings.FromAddress,
                Name = _emailSettings.FromName
            };

            var sendGridMessage = MailHelper.CreateSingleEmail(from, to, subject, emailBody, emailBody);
            var response = await client.SendEmailAsync(sendGridMessage);

            _logger.LogInformation("Email sent");

            if (response.StatusCode == System.Net.HttpStatusCode.Accepted || response.StatusCode == System.Net.HttpStatusCode.OK)
                return true;

            _logger.LogError("Email sending failed");

            return false;
        }
    }
```

Configure this in _InfrastructureServiceRegistration_ at same location as below,

```bash
public static class InfrastructureServiceRegistration
    {
        public static IServiceCollection AddInfrastructureServices(this IServiceCollection services, IConfiguration configuration)
        {
            services.Configure<EmailSettings>(configuration.GetSection("EmailSettings"));
            services.AddTransient<IEmailService, EmailService>();

            return services;
        }
    }
```


Then, send email at your service,

```bash
public IEmailClient _emailService;
        private readonly INotyfService _notyf;
        private readonly IAccountService _service;

        public AccountController(IEmailClient emailService,INotyfService notfy, IAccountService service)
        {
            _notyf = notfy;
            _emailService = emailService;
            _service=service;
        }

        public IActionResult Login()
        {
            return View();
        }

        [HttpPost]
        public async Task<IActionResult> LoginAsync(Login login)
        {

            if (ModelState.IsValid)
            {
           
                LoginResponse loginResponse = await _service.Login(login);
                if (loginResponse.UserName != null)
                {
                    HttpContext.Session.SetString("UserName", loginResponse.UserName);
                    _notyf.Success("Logged In Successfully");
                    // Email Configuration
                    Email _email = new Email();
                    _email.To = loginResponse.Email;
                    _email.Body = "You logged in Successfully";
                    _email.Subject = "Confirmation Email";
                    _emailService.SendEmail(_email);
                    return RedirectToAction("Index", "Home");
                }
                else
                {
                   
                    _notyf.Error(loginResponse.Message);
                    return View();
                }

            }
            else
            {
                return View();
            }           
        }
```



