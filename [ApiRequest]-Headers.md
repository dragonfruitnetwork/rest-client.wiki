In some cases developers may want to send a specific header for that request only. This can be achieved by using the `Headers` property:

```cs
// set auth header
request.Headers.Value.Add("Authorization", "abcdef");

// or using the fluent api
request.WithHeader("X-Api-Key", "abcdef");
```

