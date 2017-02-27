#### 4. Wstrzykiwanie zależności

- Dodaj interfejs i klase DebugMailService

```csharp
public interface IMailService
{
	void SendMail(string to, string from, string subject, string body);
}

public class DebugMailService : IMailService
{
	public void SendMail(string to, string from, string subject, string body)
	{
		Debug.WriteLine($"Sending Mail: To : {to} From: {from}, Subject: {subject}, Body: {body}");
	}
}
```
	
- Wstrzyknij IMailService do kontrolera

```c#
private IMailService _mailService;

public HomeController(IMailService mailService)
{
	_mailService = mailService;
}
```
	
- Skonfiguruj DI

```c#
services.AddTransient<IMailService, DebugMailService>();
```
	
- DI Environment settings

```csharp
private IHostingEnvironment _env;

public Startup(IHostingEnvironment env)
{
	_env = env;
}
--------------
if (_env.IsDevelopment())
{
	services.AddTransient<IMailService, DebugMailService>();
}
else
{
	/// real mail service
}
```
	
> Service Lifetimes: Transient, Scoped, Singleton
> 
> https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection

- HomeController

```csharp
[HttpPost]
public IActionResult Contact(ContactVM model)
{
	if (ModelState.IsValid)
	{
		_mailService.SendMail("marek@headchannel.co.uk", model.Email, "sdfdsf", model.Message);
		return RedirectToAction("Contact");
	}
	return View();
}
```