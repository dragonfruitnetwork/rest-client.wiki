An `ApiFileRequest` is used to download a file in the same way you'd get data to be deserialized. You invoke it in the same way as an `ApiRequest` but without the type param (`<T>`)

> these only support GET requests and require 2 pieces of info: the Path and the Destination. Query params still work here though.

```c#
public class BasicFileRequest : ApiFileRequest
{
    public override string Path => "https://example.com/file-1.zip";
    public override string Destination => @"C:\Users\User\Desktop\file.zip";

    //this is the default file mode, you can customise this if you want to reject overwrites at the cost of an exception and wasted bandwidth (¬_¬ )
    public override FileMode FileCreationMode => FileMode.Create;
}
```