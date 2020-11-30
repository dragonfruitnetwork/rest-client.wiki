An `ApiClient` is essentially an easy-to-use `HttpClient` with a set of built in methods for managing requests and the default data sent with them.

### Notes & Best Practises

- Create a single instance for the service you're targeting - either `static` or as a `Singleton` service (if using it in dependency-injection)
- Override methods like `ValidateAndProcess<T>` when you need to fine-tune the validation process