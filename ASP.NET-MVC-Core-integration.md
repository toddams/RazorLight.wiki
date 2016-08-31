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
- **Inject services to your templates**
````CSharp
@inject MyProject.TestViewModel myModel
````