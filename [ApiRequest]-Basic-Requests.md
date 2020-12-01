In the event creating a class for a request is over-the-top (like a single url), you can use the `BasicApiRequest` and `BasicApiFileRequest` classes to construct the `ApiRequest` and pass that to the `ApiClient`.

```cs
// create a google search request
var request = new BasicApiRequest("https://google.com/search").WithQuery("q", "weather today");

// download a file from a website
var request = new BasicApiFileRequest("https://example.com/file.zip");
```

the `BasicApiFileRequest` has more overloads that allow you to fine-tune the download destinations. See the [source code](https://github.com/dragonfruitnetwork/DragonFruit.Common/blob/be90a217608a2d2d44211f9c20e08f126166cf5f/DragonFruit.Common.Data/Basic/BasicApiFileRequest.cs#L17-L41) for reference.

Note these only support `GET` requests and can be limiting. In a lot of cases it is better to create a dedicated class for the request.