The @model syntax is not supported. See [issue 14](https://github.com/adoconnection/RazorEngineCore/issues/14)

If you like to have IntelliSense in Visual Studio, you could use `@inherits` and `RazorEngineTemplateBase<T>`

For example, instead of writing:

```
@model MyModel
```

write this:

```
@inherits RazorEngineCore.RazorEngineTemplateBase<MyModel>
```

