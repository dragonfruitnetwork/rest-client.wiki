In some cases, the `ToString` overload will not produce a desired result, especially if the type is a collection, as it will return the type name instead of the contents. When providing a collection, you can add extra arguments to the `QueryParameter` or `FormParameter` to inform the request builder that the collection is to be enumerated over.

A basic example looks like:

```cs
[QueryParameter("data", CollectionConversionMode.Recursive)]
public string[] Collection { get; set; } = new[] { "a", "b", "c" };
```

Without the enum, this would return something like `data=System.Array<>`. Instead it returns `data=a&data=b&data=c`

There are different "modes" for enumerating over a collection, as described below:

| Mode                                  | Description                                     | Example                         | Notes                                                                                               |
|---------------------------------------|-------------------------------------------------|---------------------------------|-----------------------------------------------------------------------------------------------------|
| CollectionConversionMode.Recursive    | Duplicates the key for each element             | `data=a&data=b&data=c`          |                                                                                                     |
| CollectionConversionMode.Unordered    | Duplicates the key and suffixes indexer symbols | `data[]=a&data[]=b&data[]=c`    |                                                                                                     |
| CollectionConversionMode.Ordered      | Duplicates the key and adds the index number    | `data[0]=a&data[1]=b&data[2]=c` |                                                                                                     |
| CollectionConversionMode.Concatenated | Joins each element with a string separator      | `data=a,b,c`                    | To change the default character used, supply the attribute with the `CollectionSeparator` parameter |