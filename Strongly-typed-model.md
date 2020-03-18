RazorEngineCode use slighly different approach on strongly typed model, instead of allowing to specify model type it forces you to use custom templete base either existing `RazorEngineTemplateBase<T>` or your own that inherits `RazorEngineTemplateBase`



```cs
string content = "Hello @Model.Name";

// yeah, heavy definition
RazorEngineCompiledTemplate<RazorEngineTemplateBase<TestModel>> template = razorEngine.Compile<RazorEngineTemplateBase<TestModel>>(content);

string result = template.Run(instance =>
{
    instance.Model = new TestModel()
    {
        Name = "Hello",
        Items = new[] {3, 1, 2}
    };
});

Console.WriteLine(result);
```