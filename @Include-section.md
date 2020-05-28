Maintainer strongly believes implementing `@include` section is unnecessary complexity for standalone RazorEngine.
1. Since RazorEngine.Compile accept template as a string, one will need also to accept a `Dictionary (key, template)` to be able to resolve `@Include`

2. It is easily implementable outside of RazorEngine

# Extension

## Usage
At the end we would like to have code like this:
Supply `primary template` and `sections`, and `model` and see the result as a string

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

            IDictionary<string, string> includes = new Dictionary<string, string>()
            {
                    { "outer", "This is Outer include, <@Model.Title>, @Include(\"inner\")"  },
                    { "inner", "This is Inner include"  }
            };

            RazorEngine razorEngine = new RazorEngine();

            MyCompiledTemplate compiledTemplate = razorEngine.Compile(template, includes);

            string result = compiledTemplate.Run(new {Title = "Hello"});

            Console.WriteLine(result);
            Console.ReadKey();
        }
    }
}
```

**Output**
```
<h1>Hello</h1>
This is Outer include, <Hello>, This is Inner include
```

## Custom template base
Lets make custom template base with `Include` function. It will be available as `@Include("footer")` in template.  We will inialize `IncludeCallback` just before running template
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

## RazorEngine extension
This wrapper will accept template and includes as a strings or `CompiledTemplate`'s

```cs
public static class RazorEngineCoreExtensions
{
    public static MyCompiledTemplate Compile(this RazorEngine razorEngine, string template, IDictionary<string, string> includes)
    {
        return new MyCompiledTemplate(
                razorEngine.Compile<MyTemplateBase>(template),
                includes.ToDictionary(
                        k => k.Key,
                        v => razorEngine.Compile<MyTemplateBase>(v.Value)));
    }
}
```

```cs
public class MyCompiledTemplate
{
    private readonly RazorEngineCompiledTemplate<MyTemplateBase> compiledTemplate;
    private readonly Dictionary<string, RazorEngineCompiledTemplate<MyTemplateBase>> compiledIncludes;

    public MyCompiledTemplate(RazorEngineCompiledTemplate<MyTemplateBase> compiledTemplate, Dictionary<string, RazorEngineCompiledTemplate<MyTemplateBase>> compiledIncludes)
    {
        this.compiledTemplate = compiledTemplate;
        this.compiledIncludes = compiledIncludes;
    }

    public string Run(object model)
    {
        return this.Run(this.compiledTemplate, model);
    }

    public string Run(RazorEngineCompiledTemplate<MyTemplateBase> template, object model)
    {
        return template.Run(instance =>
        {
            if (!(model is AnonymousTypeWrapper))
            {
                model = new AnonymousTypeWrapper(model);
            }

            instance.Model = model;
            instance.IncludeCallback = (key, includeModel) => this.Run(compiledIncludes[key], includeModel);
        });
    }

    public void Save()
    {
        /*
        TODO

        this.compiledTemplate.SaveToFile();
        this.compiledTemplate.SaveToStream();

        foreach (var compiledInclude in this.compiledIncludes)
        {
            compiledInclude.Value.SaveToFile();
            compiledInclude.Value.SaveToStream();
        }
        */
    }

    public void Load()
    {
        // TODO
    }
}
```

