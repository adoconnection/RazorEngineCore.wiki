Maintainer strongly believes implementing `@include` section is unnecessary complexity for standalone RazorEngine.
1. Since RazorEngine.Compile accept template as a string, one will need also to accept a `Dictionary (key, template)` to be able to resolve `@Include`

2. In is easily implementable outside of RazorEngine

# Quick start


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

## RazorEngine wrapper
This wrapper will accept template and includes as a strings or `CompiledTemplate`'s

```cs
public class MyRazorEngine
{
    // slow
    public string Render(string template, IDictionary<string, string> includes, object model)
    {
        RazorEngine razorEngine = new RazorEngine();

        RazorEngineCompiledTemplate<MyTemplateBase> compiledTemplate = razorEngine.Compile<MyTemplateBase>(template);
        Dictionary<string, RazorEngineCompiledTemplate<MyTemplateBase>> compiledIncludes = includes.ToDictionary(
            k => k.Key,
            v => razorEngine.Compile<MyTemplateBase>(v.Value));

        return this.Render(compiledTemplate, compiledIncludes, model);
    }

    // fast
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
