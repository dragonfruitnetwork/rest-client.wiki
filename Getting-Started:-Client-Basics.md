Most of the work is done by `ApiClient`s.

An `ApiClient` Manages a `HttpClient` that is responsible for completing all the requests.
The most basic setup looks something like:

```c#
var client = new ApiClient()
{
    UserAgent = "DragonFruit.Common"
}
```

This creates a new `ApiClient` with the header `User-Agent: DragonFruit.Common`. This will allow you to perform any supported `ApiRequest` using the `Perform<T>()` function.

These should be created for each major service and kept for the lifetime of the process. If you use these, set them to static or use a dependency-injection framework to keep these accessible.