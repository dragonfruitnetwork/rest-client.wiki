The DragonFruit.Common API Framework can look confusing to start with but once you understand the flow it is easy and makes sense.

The basic flow is:

- You create an `ApiClient` or your own implementation of `ApiClient` for interacting with a specific service (one for the lifetime of the process)
- You create an `ApiRequest` with all the query string, headers, body-data, etc. to contact a web-based resource (usually to get some data)
- You map the response into a class
- You tell the client to `Perform<ResponseClass>(request)` and it'll get the data, and deserialize it using the `ISerializer` passed (which defaults to `ApiJsonSerializer`, which uses `Newtonsoft.Json`)

> If you're feeling good then you can create extensions for your request that takes the input, creates the request and returns the processed response!