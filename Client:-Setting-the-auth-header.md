## Note
If you're running this on a server, and dealing with lots of different auth tokens (like an OAuth `/me` request, see the [Request: Customising Headers ](https://github.com/dragonfruitnetwork/DragonFruit.Common/wiki/Request:-Customising-Headers) wiki page)

### I need to auth using a static key in a header (`Authorization` Header)

You can create a `new ApiClient()` then set the `Authorization` property to your scheme + key:

```c#
var client = new ApiClient()
{
    UserAgent = "API Client",
    Authorization = "Basic abcdef"
};
```

### I need to auth with a custom header, like `x-api-key`

You can create a `new ApiClient()` then use the `CustomHeaders` Property to add custom headers

```c#
var client = new ApiClient();
client.CustomHeaders.Add("x-api-key","apikey");
```

### I need to auth with something similar to a bearer token (time limited)

You should create an abstract implementation of the `ApiClient`, with an abstract method for getting the token, override the Perform<T> method and check for a valid token, and if it's not valid call the abstract method (which should also store the access key in case of restart) then reconfigure the header you used.

Your token model should have a `DateTimeOffset` or something similar for verifying the validity of the token

See [Orbit-API's `OrbitClient`](https://github.com/dragonfruitnetwork/Orbit-API/blob/master/DragonFruit.Orbit.API/OrbitClient.cs) and [`OsuSessionToken`](https://github.com/dragonfruitnetwork/Orbit-API/blob/master/DragonFruit.Orbit.API/Objects/Auth/OsuSessionToken.cs) to get what we mean

### What about in the request url, like `?k=apikey`?
In this case, you should create an implementation of the `ApiClient` with a property holding this key (private is fine here).

You should then create an implementation of the `ApiRequest`, specifically for these types of requests, with an `internal` property holding your key, with a `QueryParameter` decoration like:

```c#
public class QueryAuthRequest : ApiRequest
{
    [QueryParameter("k")]
    internal string ApiKey { get; set; }
}
```

in your client you can then create a method that catches these types of requests and injects them in:

```c#
public class DragonFruitClient : ApiClient
{
    public T Perform<T>(QueryAuthRequest requestData) where T : class
    {
        //if you decided public for `requestData.ApiKey` you could also check if it's already been set and leave it alone in that case?
        requestData.ApiKey = ApiKey; 
        return base.Perform<T>(requestData);
    }
}
```