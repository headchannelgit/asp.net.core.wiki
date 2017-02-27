##### 1.1. Struktura projektu
- **Program.cs** [ASP.NET Core Fundamentals](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/)
  - _Kestrel_
     > Kestrel is a cross-platform web server for ASP.NET Core based on **libuv**, a cross-platform asynchronous I/O library.
     > 
     > **Libuv** is a multi-platform support library with a focus on asynchronous I/O. It was primarily developed for use by Node.js, but it's also used by Luvit, Julia, pyuv, and others.
  - _Content root_
     > The content root is the base path to any content used by the app, such as its views and web content. By default the content root is the same as application base path for the executable hosting the app; an alternative location can be specified with WebHostBuilder.
  - _Web root_
     > The web root of your app is the directory in your project for public, static resources like css, js, and image files. The static files middleware will only serve files from the web root directory (and sub-directories) by default. The web root path defaults to /wwwroot, but you can specify a different location using the WebHostBuilder.
  - UseIISIntegration - *web.config*
- **Startup.cs** [ASP.NET Core Application Startup](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup)
  - _The Configure method_
     > The Configure method is used to specify how the ASP.NET application will respond to HTTP requests. The request pipeline is configured by adding [middleware](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware) 
  - _The ConfigureServices method_
     > The ConfigureServices method in the Startup class is responsible for defining the services the application will use, including platform features like Entity Framework Core and ASP.NET Core MVC. Initially,

     - !! Usuń obsłuę wyjatków. Pokażemy ją później !!
	```c#
	public void ConfigureServices(IServiceCollection services)
	{
		// Add framework services.
		services.AddDbContext<ApplicationDbContext>(options =>
			options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));

		services.AddIdentity<ApplicationUser, IdentityRole>()
			.AddEntityFrameworkStores<ApplicationDbContext>()
			.AddDefaultTokenProviders();

		services.AddMvc();

		// Add application services.
		services.AddTransient<IEmailSender, AuthMessageSender>();
		services.AddTransient<ISmsSender, AuthMessageSender>();
	}
	```

##### 1.2. **Middleware** 
> https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware
> https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware#built-in-middleware

##### 1.3. Static Files, Default Files

* Utwórz plik index.html, wrzuć do wwwroot.
* Uruchom projekt w przeglądarce i pokaż że plik się nie wyświetli
* Dodaj obsługę plików statycznych
    ```c#
    app.UseStaticFiles();
    ```
    > Pokaż dodane referencje w project.json 
    > Pokaż że zadziałało

    * Alternatywnie można dodać referencje poprzez project.json
    ```c#
    "Microsoft.AspNetCore.StaticFiles": "1.0.0"
    ```
* Dodaj obsługę domyślnych plików

  Zła kolejność (pokaż i napraw)
    ```c#
    app.UseStaticFiles();
    app.UseDefaultFiles();
    ```