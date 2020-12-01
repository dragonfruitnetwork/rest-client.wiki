There is a very primitive fluent api available for setting headers outside of the request constuctor with minimal code. It is exposed as an extension method and can be used like below:

```cs
// sets the key and value
request.WithHeader("header", "abcdef");

// key already predefined
request.WithAuthHeader("Bearer abcdef");
```