The examples extend the Quickstart examples from [Readme.md](https://github.com/toddams/RazorLight#embeddedresource-source).   
## Embedded Resource 
If I have a template MyTemplate.cshtml embedded resource  in folder  TemplatesFolder and MyModel myModel

 `var body = await GenerateEmailBodyAsync(myModel, "TemplatesFolder." + templateFileName);`

where

        private async Task<string> GenerateEmailBodyAsync(MyModel myModel , string templatePath )
        {
            var engine = new RazorLightEngineBuilder()
                .UseEmbeddedResourcesProject(typeof(Program))
                .UseMemoryCachingProvider() 
                .Build();
             string result = await engine.CompileRenderAsync(templatePath , myModel ,  null);
            return result;
        }

