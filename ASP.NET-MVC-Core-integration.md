- **Add package**

    ````Install-Package RazorLight.MVC````

- **Add RazorLight services in Startup.cs**

````CSharp
public void ConfigureServices(IServiceCollection services)
{
    ....
    services.AddRazorLight("/Views"); // <- This one
    ....
}
````

- **Retreive IRazorLightEngine instance from controller constructor**
````CSharp
private readonly IRazorLightEngine engine;

public HomeController(IRazorLightEngine engine)
{
    this.engine = engine;
}
````
- **Inject services to your templates**
````CSharp
@inject MyProject.TestViewModel myModel
````