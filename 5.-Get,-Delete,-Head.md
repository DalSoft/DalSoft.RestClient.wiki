Get, Delete and Head perform a HTTP request on a resource, they take two parameters both are optional, first parameter is an value representing the resource identity (must be a [primitive type](https://msdn.microsoft.com/en-us/library/aa711900%28v=vs.71%29.aspx) type), the second parameter is a Dictionary<string,string> the key is a string representing the header field for example "Accept", and the value is a string representing the header field value for example "application/json".

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users.Get(1, new Dictionary<string, string> {{ "Accept", "application/json" }});
```

```cs
//Perform a HTTP GET to http://jsonplaceholder.typicode.com/users/1
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users(1).Get();
```

Get, Delete and Head also optionally take an value (must be a [primitive type](https://msdn.microsoft.com/en-us/library/aa711900%28v=vs.71%29.aspx) ) representing the resource identity.

```cs
//Perform a HTTP GET to http://jsonplaceholder.typicode.com/users/1
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users().Get(1);
```

> You can find more usage examples in the DalSoft.RestClient.Test.Unit and DalSoft.RestClient.Test.Integration projects.