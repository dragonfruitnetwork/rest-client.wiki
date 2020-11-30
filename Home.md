DragonFruit Data libraries aim to make it easy to interact with web and file APIs.

### Summary

- `ApiRequest` generates a `HttpRequestMessage`
- `ApiFileRequest` extends a `ApiRequest`, providing the facility to download a file to a specified path
- `BasicApiRequest` extends a `ApiRequest`, allowing the user to provide a url directly without needing to create a request class
- `ApiClient` wraps a `HttpClient` and manages the headers, modifications and disposal
- `ISerializer` allows different data types to be deserialized into respective classes.
- `FileServices` wraps `FileStream`, `JsonSerializer` and `JsonTextWriter`
- `WebServices` can be used for a _really_ basic `ApiClient` + `ApiRequest` combo, as a static service