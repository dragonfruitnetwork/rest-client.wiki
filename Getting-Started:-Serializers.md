Sometimes you don't want to use JSON and need something different. That's where the `ISerializer` comes in. 

The `ISerializer` is responsible for converting the response string to a class, or the request body to a string readable by the target server

### Pre-Packaged Serializers

- [ApiJsonSerializer](https://github.com/dragonfruitnetwork/DragonFruit.Common/blob/master/DragonFruit.Common.Data/Serializers/ApiJsonSerializer.cs) (default serializer)
- [ApiXmlSerializer](https://github.com/dragonfruitnetwork/DragonFruit.Common/blob/master/DragonFruit.Common.Data/Serializers/ApiXmlSerializer.cs)

### Creating a custom serializer

In you code, create a class that implements `ISerializer` then use the info from the section below to utilize it.

### Using a non-default serializer

All you need to do is change the `Serializer` property of the client you want to change:

```c#
var client = new ApiClient(); // Serializer = ApiJsonSerializer (by default)
var xmlClient = new ApiClient(new ApiXmlSerializer()); // Serializer = ApiXmlSerializer
```