The @model syntax is not supported. See [issue 12](https://github.com/adoconnection/RazorEngineCore/issues/12)

If you like to have intelliSense in Visual Studio, you could use `@inherits` and `RazorEngineTemplateBase<T>`

For example, instead of writing:

```
@model MyModel
```

write this:

```
@inherits RazorEngineCore.RazorEngineTemplateBase<MyModel>
```

