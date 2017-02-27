#### 5. Configuration file

- Add config.json

```json
{
	"MailSettings": {
	"ToAddress": "sdfds@sdfds.pl"
	},
	"ConnectionStrings": {
	"DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=_CHANGE_ME;Trusted_Connection=True;MultipleActiveResultSets=true"
	}
}
```
	
- Startup.cs - zmodyfikuj konstruktor

```c#
private IConfigurationRoot _config;
...
public Startup(IHostingEnvironment env)
...
	var builder = new ConfigurationBuilder()
		.SetBasePath(_env.ContentRootPath)
		.AddJsonFile("config.json")
		.AddEnvironmentVariables();

	_config = builder.Build();
}
public void ConfigureServices(IServiceCollection services)
{
	services.AddSingleton(_config);
...
```
	
- Dodaj DI do kontrolera, i użyj wartości z configa

```c#
private IConfigurationRoot _config;

public HomeController(IMailService mailService, IConfigurationRoot config)
{
	_mailService = mailService;
	_config = config;
}
...
	_config["MailSettings:ToAddress"]
...
```
