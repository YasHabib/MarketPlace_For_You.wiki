# In SendGrid
* Create API Key and Sender Authentication email, store the API key in a safe place
* After adding Dependency, Select user's name and Setup Guide 
* * Integrate using out web api or SMTP relay
* * Select Web Api and choose language
* * Copy the code or see Service layer

# In Service
* Add SendGrid dependency NuGet Package
* Create an interface with parameters toEmail, Subject, Content (if required, more)
* Create a class and inherit the interface. Create a method 
```

        private IConfiguration _configuration;

        public EmailService(IConfiguration configuration)
        {
            _configuration = configuration;
        }   

        public async Task SendEmail(string toEmail, string sub, string content)
        {
            var apiKey = Environment.GetEnvironmentVariable("NAME_OF_THE_ENVIRONMENT_VARIABLE_FOR_YOUR_SENDGRID_KEY");
            var client = new SendGridClient(apiKey);
            var from = new EmailAddress("test@example.com", "Example User");
            var subject = "Sending with SendGrid is Fun";
            var to = new EmailAddress("test@example.com", "Example User");
            var plainTextContent = "and easy to do anywhere, even with C#";
            var htmlContent = "<strong>and easy to do anywhere, even with C#</strong>";
            var msg = MailHelper.CreateSingleEmail(from, to, subject, plainTextContent, htmlContent);
            var response = await client.SendEmailAsync(msg);
        }

```

# In appsettings
* Add "SendGridAPIKey":"*api key copied before*"

# In Program.cs
Add dependency

