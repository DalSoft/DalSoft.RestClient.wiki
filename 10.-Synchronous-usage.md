The HTTP methods don't support synchronous usage but as they return a Task you can just call Result.

Example usage:
```cs
dynamic client = new RestClient(BaseUri);
client.Posts(1).Get().Result;
```