Common requirements of a `HttpClient` is setting headers like the `Authorization` and `User-Agent` headers. Both of these have special properties that can be used out-the-box:

```cs
// to set the Authorization header
client.Authorization = "abcdef";

// to set the User-Agent header
client.UserAgent = "Chrome 81";
```

In the case that you need a header that doesn't have a property:

```cs
// set the header X-Api-Key
client.Headers["X-Api-Key"] = "abcdef";
```

Headers modified will be applied as soon as the next request is made (from any source), where the method will block until all currently running requests are finished then apply all changes in the order they were added. Headers set to `null` are removed.