By default, the library uses a built-in `ISerializer` called `ApiJsonSerializer` that is used to convert the response data to the class provided in `Perform<T>()`. Developers can create their own `ISerializer` and pass it into the `ApiClient` as a property, where it will be used for all future requests:

```cs
// uses the default serializer using a japanese culture for things like datetime parsing
client.Serializer = new ApiJsonSerializer(new CultureInfo("ja-JP"));
```

More information on how to create a custom serializer can be found in the Serializer section of the wiki