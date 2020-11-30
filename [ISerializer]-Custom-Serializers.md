Developers can create their own serializers for use by the `ApiClient` in 3 steps:

1. Create a class that inherits `ISerializer`
2. Fill in the methods exposed (and the content-type) header
3. Instantiate it and pass it into as the Serializer