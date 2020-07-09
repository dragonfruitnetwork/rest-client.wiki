The DragonFruit.Common Library is designed to make writing API wrappers easy and simple, with maintenance and alterations easy to adapt to.

The Library is split into 2 parts:

### API Framework

This is the main component that essentially controls a `HttpClient` in a way that is fast, memory-flexible and interactable with different serializations (Json, XML, etc.)

### Services

These are static methods that are used in smaller tasks, like saving a file (`FileService.WriteFile`) or getting a one-off item (`WebServices.StreamObject<T>(string url)`)
