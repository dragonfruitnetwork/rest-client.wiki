Setting the contents of a query string or a form-encoded body is easy because we can reflect the types that have been marked as a query/form parameter:

```cs
[QueryParameter]
public string Name { get; set; } = "John"; // this would serialise to Name=John

[QueryParameter("name")]
public string Name { get; set; } = "John"; // this would serialise to name=John
```

The same can be achieved by changing `QueryParameter` to `FormParameter`
