After configuring the client, we need to make a request for the client to make. This is done in one of two forms:

## `APIRequest`

An `ApiRequest` is a configurable request with space for setting params (form/query) and for body-based requests, the body itself.
The basic flow is:

1. Create a request class
2. Instantiate the class (create a `new YourApiRequest()` and fill the data)
3. Pass it into the client like `client.Perform<TResponse>(request);`

### Basic Request (with query params)

```c#
public class BasicGetRequest : ApiRequest
{
    public override string Path => "https://api.steampowered.com/ISteamNews/GetNewsForApp/v2";

    protected override Methods Method => Methods.Get; //if it's a get request, this isn't needed (it's the default)

    [QueryParameter("appid")]
    public uint AppId { get; set; }

    [QueryParameter("count")]
    public uint? Count { get; set; } //values that == null are excluded, so if you have a uint (non-nullable) without setting a value, it'll be included as 0

    [QueryParameter("maxlength")]
    public uint? MaxDescriptionLength { get; set; }
}
```

### POST Request (Form UrlEncoded)
```c#
public class UrlEncodedPostRequest : ApiRequest
{
    public override string Path => "";

    protected override Methods Method => Methods.Post;
    protected override DataTypes DataType => DataTypes.Encoded;

    [FormParameter("grant_type")] //this attribute tells us it's a form parameter with the name `grant_type`
    public virtual string Grant { get; }

    [FormParameter("client_id")]
    public string ClientId { get; set; }

    [FormParameter("client_secret")]
    public string ClientSecret { get; set; }
}
```

### POST Request (single serialized property)
```c#
public class SerializedPropertyPostRequest : ApiRequest
{
    public override string Path => "";

    protected override Methods Method => Methods.Post;
    protected override DataTypes DataType => DataTypes.SerializedProperty;

    [RequestBody] //this attribute tells us it's a the thing to serialize (using the client's `ISerializer`). You MUST NOT set more then one or you can expect an exception
    public virtual MyClass Body { get; }
}
```

## `ApiFileRequest`

An `ApiFileRequest` is err... well, a file request. You invoke it in the same way as an `ApiRequest` but without the type param (`<T>`)

> these only support GET requests and require 2 pieces of info: the Path and the Destination. Query params still work here though.

```c#
public class BasicFileRequest : ApiRequest
{
    public override string Path => "https://example.com/file-1.zip";
    public override string Destination => @"C:\Users\User\Desktop\file.zip";

    //this is the default file mode, you can customise this if you want to reject overwrites at the cost of an exception and wasted bandwidth (¬_¬ )
    public override FileMode FileCreationMode => FileMode.Create;
}
```