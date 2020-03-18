

```cs
public class MyTemplateBase : RazorEngineTemplateBase
{
    public Func<string, object, string> IncludeCallback;

    public string Include(string key, object model = null)
    {
        return this.IncludeCallback(key, model);
    }
}
```


```cs
public class MyRazorEngine
{
    public string Render(string template, IDictionary<string, string> includes, object model)
    {
        RazorEngine razorEngine = new RazorEngine();

        RazorEngineCompiledTemplate<MyTemplateBase> compiledTemplate = razorEngine.Compile<MyTemplateBase>(template);
        Dictionary<string, RazorEngineCompiledTemplate<MyTemplateBase>> compiledIncludes = includes.ToDictionary(
            k => k.Key,
            v => razorEngine.Compile<MyTemplateBase>(v.Value));

        return this.Render(compiledTemplate, compiledIncludes, model);
    }
    public string Render(RazorEngineCompiledTemplate<MyTemplateBase> compiledTemplate, IDictionary<string, RazorEngineCompiledTemplate<MyTemplateBase>> compiledIncludes, object model)
    {
        return compiledTemplate.Run(instance =>
        {
            if (!(model is AnonymousTypeWrapper))
            {
                model = new AnonymousTypeWrapper(model);
            }

            instance.Model = model;
            instance.IncludeCallback = (key, includeModel) => Render(compiledIncludes[key], compiledIncludes, includeModel);
        });
    }
}
```


```cs
namespace ConsoleApp11
{
    class Program
    {
        static void Main(string[] args)
        {
            string template = @"
                <h1>@Model.Title</h1>

                @Include(""outer"", Model)
            ";

            IDictionary<string, string> includesDictionary = new Dictionary<string, string>()
            {
                { "outer", "This is Outer include, <@Model.Title>, @Include(\"inner\")"  },
                { "inner", "This is Inner include"  }
            };


            MyRazorEngine myRazorEngine = new MyRazorEngine();

            string result = myRazorEngine.Render(template, includesDictionary, new { Title = "Hello"});

            Console.WriteLine(result);
            Console.ReadKey();
        }


    }
}
```