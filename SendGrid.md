# What is SendGrid

SendGrid is a cloud-based email marketing tool that assists marketers and developers with campaign management and audience engagement. 

# Features of SendGrid

* Email Template Engine.
* Custom API Integration.
* Marketing Email Services.
* Feedback Loop.
* Reputation Monitoring.
* DKIM Customization.
* SMTP Relay.
* Suppression List Management.

# Installation

Go to nuget package manager and search for SendGrid then choose SendGrid and click install

# Example

In our email client class we are using SendGrid to send emails.

Code snippet for the same

```bash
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
```