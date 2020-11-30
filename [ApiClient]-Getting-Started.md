To create an `ApiClient` you need to create an instance of the `ApiClient` class (or an inherited one):
```cs
namespace App
{
   internal static class Shared
   {
        public static ApiClient Client { get; } = new ApiClient();
   }
}
```

This will create a new `ApiClient` accessible from `App.Shared.Client`
> Note the property is static - you don't dispose of them as this is done for you.

If you are making an API for a specific service, and need finer control of the functions exposed, you can create an extended class and override the functions provided. It's recommended to produce an extension of `ApiRequest` where you can intercept the requests and perform custom checks (like auth header validation)

For examples of this, see the [`Dragon6Client`](https://github.com/dragonfruitnetwork/Dragon6-API/blob/9ad89015504610cc76bc7d6c5cfb5ec2749bb9fc/DragonFruit.Six.API/Dragon6Client.cs#L73-L85) and [`UbiApiRequest`](https://github.com/dragonfruitnetwork/Dragon6-API/blob/9ad89015504610cc76bc7d6c5cfb5ec2749bb9fc/DragonFruit.Six.API/Data/Requests/Base/UbiApiRequest.cs#L10-L12) classes

Once you've created your `ApiClient`, you can create a request and response model to get your data.