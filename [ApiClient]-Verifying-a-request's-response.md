By default, any request made using `Perform<T>` will be processed using the `ValidateAndProcess<T>` function, which will automatically throw in the event the status code reports a "failed" request. In some cases this may not be desired and you may want to modify a header and then resend the request.

You can override the method and customise the behaviour:

```cs
protected override T ValidateAndProcess<T> (HttpResponseMessage response, HttpRequestMessage request) where T : class
{
    // filter out http codes here
    return response.StatusCode switch
    {
        HttpStatusCode.NoContent => default,

        _ => base.ValidateAndProcess<T>(response, request)
    }
}
```

