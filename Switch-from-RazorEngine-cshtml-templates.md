## Classic RazorEngine code

```cs
if (Engine.Razor.IsTemplateCached(TemplateName, typeof(BaseEmailModel)))
{
    parsedContent = Engine.Razor.Run(TemplateName, typeof(BaseEmailModel), model);
}
else
{
    var viewPath = Path.Combine(Statics.EmailTemplatesPath, $"{TemplateName}.cshtml");
    var viewContent = ReadTemplateContent(viewPath);
    parsedContent = Engine.Razor.RunCompile(viewContent, TemplateName, null, model);
}
```

## RazorEngineCore code
```cs
private static ConcurrentDictionary<string, IRazorEngineCompiledTemplate> TemplateCache = new ConcurrentDictionary<string, IRazorEngineCompiledTemplate>();
```

```cs
IRazorEngineCompiledTemplate compiledTemplate = TemplateCache.GetOrAdd(TemplateName, name =>
{
   RazorEngine razorEngine = new RazorEngine();
   string viewPath = Path.Combine(Statics.EmailTemplatesPath, name + ".cshtml");
   return razorEngine.Compile(File.ReadAllText(viewPath));
});

return compiledTemplate.Run(model); 
```

## Template
You need to remove the `@model` directive from the template, as RazorEngineCore controls the model.
If you use a strongly typed model and would like to keep IntelliSense suggestions, put the `@inherits` directive on top of the template:
```cs
@inherits RazorEngineCore.RazorEngineTemplateBase<MyModel>
...
```