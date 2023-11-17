Templates can be debugged in VisualStudio. 

1. Compile template with ```IncludeDebuggingInfo()``` option. It will produce and keep PDB and Template source code.
```cs
IRazorEngineCompiledTemplate template2 = razorEngine.Compile(templateText, builder =>
{
    builder.IncludeDebuggingInfo();
});
```

2. Call ```EnableDebugging()``` before running template, it will write template source code to your active directory thus enabling VS to step into template.
```cs
template2.EnableDebugging(); // optional path to output directory

string result = template2.Run(new
{
    Title = "Welcome"
});
```


3. Use ```   @{ Breakpoint(); } ``` code to stop at particular line