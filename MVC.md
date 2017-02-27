## 2. MVC 6
 
##### 2.1. Obsługa MVC
- Utwórz kontroler Home + Widok
- Dodaj referencje do MVC bezpośrednio przez **Project.Json**
    ```json
       "Microsoft.AspNetCore.Mvc": "1.1.1"
    ```

- Dodaj **middleware** dla MVC
   ```csharp
    app.UseMvc();
   ```
  > Pokaż że wciąż MVC nie działa
- Zarejestruj DI dla MVC
    ```csharp
    services.AddMvc();
    ```
  > Pokaż że wciąż MVC nie działa
- Dodaj domyślną route
    ```csharp
            app.UseMvc(config =>
           {
               config.MapRoute(
                   name: "Default",
                   template: "{controller}/{action}/{id?}",
                   defaults: new { controller = "Home", action = "Index" }
                   );
           });
    ```

- Dodaj plik layout /Views/Shared/_Layout.cshtml
- Utwórz _ViewStart.cshtml aby przypisać na wszystkich widoków domyślny layout
    ```html
    @{
    Layout = "_Layout";
    }
    ```
##### 2.2. Pokaż obsługę wyjątków
  > Dodaj wyjatek w akcji Index, pokaż że pomimo błędu nie widzimy detali błędu.
- Dodaj middleware dla Develoepr Exception Page
    ```c#
    app.UseDeveloperExceptionPage();
    ```
    Można tak:
   ```c#
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
     ```
     lub tak:

     ```c#
    if (env.IsEnvironment("Development"))
    {
        app.UseDeveloperExceptionPage();
    }
    ```
- Pokaż zmienna ASPNETCORE_ENVIRONMENT

##### 2.3. Tag Helpers
   > Tag Helpers dla bootstrap: https://github.com/dpaquette/TagHelperSamples
- Dodaj i pokaż że jeszcze nie działa
    ```html
    <a asp-controller="Home" asp-action="Index">Home</a>
    ```
- Dodaj dependencies
    ```json
    "Microsoft.AspNetCore.Mvc.TagHelpers": "1.1.1"
    ```
- Dodaj _ViewImports.cshtml, pokaż ze juz działa
    ```c#
    @addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"
    ```
- Utwórz strone Contact (controller, model, widok), pokaż ze tag helpers działają
    
    widok:

    ```html
    <form method="post">
    <label asp-for="Name"></label>
    <input asp-for="Name" />
    <label asp-for="Email"></label>
    <input type="email" asp-for="Email" />
    <label asp-for="Message"></label>
    <textarea cols="40" rows="4" asp-for="Message"></textarea>
    <div>
        <input type="submit" value="Send Message" />
    </div>
    </form>
    ```
    model:
    ```csharp
    public class ContactVM
    {
        public string Name { get; set; }
        public string Email { get; set; }
        public string Message { get; set; }
    }
    ```
    Jeśli intelisense nie działa:
    ```json
      "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    },
    ```
    > Trzeba wpis zduplikować jako dependencies i tools

- Pokaż jak utworzyć własny tag helper
    
    TagHelpers/EmailTagHelper.cs
    ```c#
    namespace TheWorld.TagHelpers
    {
        public class EmailTagHelper : TagHelper
        {
            public string Address { get; set; }
            public override void Process(TagHelperContext context, TagHelperOutput output)
            {
                output.TagName = "a";
                output.Attributes.SetAttribute("href", "mailto:" + Address);
                output.Content.SetContent(Address);
            }
        }
    }
    ```
    _ViewImports.cshtml
    ```html
    @addTagHelper "*, WebApp"
    ```
##### 2.4. TagHelpers cd. (Bootstrap)

 - Bootstrap ( **bower.json** )
    ```json
    "bootstrap": "~3.3.7"
    ```
     _layout.cshtml

    ```html
    <link href="~/lib/bootstrap/dist/css/bootstrap.css" rel="stylesheet" />
    ```
- RowTagHelper.cs
    ```csharp
    public class RowTagHelper : TagHelper
    {
        public override void Process(TagHelperContext context, TagHelperOutput output)
        {
            output.TagName = "div";
            output.Attributes.SetAttribute("class", "row");
        }
    }
    ```
- ColumnTagHelper.cs
    ```csharp
    public class ColumnTagHelper : TagHelper
    {
        public int Size { get; set; }

        public int Offset { get; set; }

        public override void Process(TagHelperContext context, TagHelperOutput output)
        {
            output.TagName = "div";
            var cssClass = $"col-md-{Size} col-md-offset-{Offset}";
            output.Attributes.SetAttribute("class", cssClass);
        }
    }
    ```
- FormGroupTagHelper.cs
    ```csharp
        public class FormGroupTagHelper : TagHelper
        {
            public override void Process(TagHelperContext context, TagHelperOutput output)
            {
                output.TagName = "div";
                output.Attributes.SetAttribute("class", "form-group");
            }
        }
    ```
