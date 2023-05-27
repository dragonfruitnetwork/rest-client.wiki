To create an `ApiClient` you need to create an instance of the `ApiClient` class (or an inherited one):
```cs
namespace App
{
   internal static class Shared
   {
        public static ApiClient Client { get; } = new ApiClient<SystemTextJsonSerializer>();
   }
}
```

This will create a new `ApiClient` accessible from `App.Shared.Client`
> Note the property is static - you don't dispose of them as this is done for you.

If you are making an API for a specific service and need to provide some additional checks to some requests, you can create a `RequestFilter` and override the `OnRequestExecuting` function. This is the recommended way to perform header checks to specific request types while preserving inheritance for filters.

For examples of this, see the [`Dragon6Client`](https://github.com/dragonfruitnetwork/Dragon6-API/blob/9ad89015504610cc76bc7d6c5cfb5ec2749bb9fc/DragonFruit.Six.API/Dragon6Client.cs#L73-L85) and [`UbiApiRequest`](https://github.com/dragonfruitnetwork/Dragon6-API/blob/9ad89015504610cc76bc7d6c5cfb5ec2749bb9fc/DragonFruit.Six.API/Data/Requests/Base/UbiApiRequest.cs#L10-L12) classes

Once you've created your `ApiClient`, you can create a request and response model to get your data.