Install via NuGet

```dos
PM> Install-Package DalSoft.RestClient
```

You start by new'ing up the RestClient and passing in the base uri for your RESTful API. Then simply chain members that would make up the resource you want to access - ending with the HTTP method you want to use. The example below will perform a GET on http://jsonplaceholder.typicode.com/users/: 

```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users.Get();
```
> Note all HTTP methods are async. See [IHttpClientFactory](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#IHttpClientFactory) for more examples and how to use RestClient with IHttpClientFactory support.