Headers can be configured at 2 levels

### Client-Level

The client level is the bottom level and serves as the "default" set. They are stored in a `HashableDictionary<string, string>` property called `CustomHeaders` (just pretend it's a `Dictionary<string, string>` to avoid confusion). You should set these headers either in an inherited constructor or after creating a `new ApiClient()`

### Request-Level

Request-Specific headers are useful when running the software on a server, where the headers for things like OAuth tokens may be specific to a user. 
> These headers are at a higher level than the client headers and if you specify a client header with the same name, it'll take the request header over the client (for this request)

These are stored in a `Lazy<IDictionary>` property called `Headers`. To use this you can use `request.Headers.Value.Add(key, value)` or `request.WithHeader(key, value)` to add a custom header for the specific request.

If you need to set an authorization header, you can use `request.WithAuthorizationHeader(value)` extension (or the above methods, if you prefer)