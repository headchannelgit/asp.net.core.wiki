#### 7. Logging

- Skonfiguruj DI

```csharp
services.AddLogging();
```
	
- Skonfiguruj ILoggerFactory

```csharp
if (env.IsEnvironment("Development"))
{
	app.UseDeveloperExceptionPage();
	loggerFactory.AddDebug(LogLevel.Information);
}
else
{
	loggerFactory.AddDebug(LogLevel.Error);
}
```
	
- Obsłuż logowanie w kontrolerze

    Konstruktor
	
```csharp
ILogger<HomeController> logger
```
	
    Index
	
```csharp
try
{
	var data = _repository.GetAllContacts();
	return View(data);

}
catch (Exception ex)
{
	_logger.LogError($"Error: {ex.Message}");
	return Redirect("/error");
}
```
	