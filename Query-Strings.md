Query is used to add a query string to the uri. Query takes one mandatory parameter an anonymous object representing the query string. The anonymous object also supports array values representing the query string.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

//http://jsonplaceholder.typicode.com/users?id=2
await client.Users().Query(new { id = 2 }).Get(); 
```

```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

//http://jsonplaceholder.typicode.com/users?id=1&id=2
await client.Users().Query(new { id = new[] { 1, 2 } }).Get(); 
```
