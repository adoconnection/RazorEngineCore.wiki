Templates can be debugged in VisualStudio. 

1. Compile template with ```IncludeDebuggingInfo()``` option. It will produce and keep PDB and Template source code.
```cs
IRazorEngineCompiledTemplate template2 = razorEngine.Compile(templateText, builder =>
{
    builder.IncludeDebuggingInfo();
});
```

Starting with **2026.10.1**, templates compiled with ```IncludeDebuggingInfo()``` are built without optimizations (```OptimizationLevel.Debug```), so local variables can be inspected in Watch / Locals windows and stepping follows template lines. Such templates run slower — do not use this option in production.

Debugging info survives ```SaveToFile()``` / ```LoadFromFile()``` (and stream variants), so a saved template can be debugged after loading as well.

2. Call ```EnableDebugging()``` before running template, it will write template source code to your active directory thus enabling VS to step into template.
```cs
template2.EnableDebugging(); // optional path to output directory

string result = template2.Run(new
{
    Title = "Welcome"
});
```

```EnableDebugging()``` throws ```RazorEngineException``` if template was compiled without ```IncludeDebuggingInfo()```.

3. Use ```@{ Breakpoint(); }``` code to stop at particular line

```Breakpoint()``` does nothing unless ```EnableDebugging()``` was called, so it is safe to leave it in templates.

4. when you run the code VS will ask you for cshtml file location
![image](https://github.com/adoconnection/RazorEngineCore/assets/499855/d93658ba-6918-4cde-9178-2d26c47ab85b)

this will be either your ```bin``` folder (current working directory) or specific path specified in ```EnableDebugging("MyTempPath")```
