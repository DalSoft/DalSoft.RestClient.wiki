## Accessing a resource by identity 

Accessing a resource by identity works as you would expect for example if your wanted to perform a GET on http://jsonplaceholder.typicode.com/users/1 you would do the following:

```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users(1).Get();
```

For GET, HEAD, DELETE you can also pass the resource identity in the method for example:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users().Delete(1);
```

> The resource identity can be any [primitive type](https://msdn.microsoft.com/en-us/library/aa711900%28v=vs.71%29.aspx) 


## Nested resources

Nested resources again work as you would expect for example if your wanted to perform a GET on http://jsonplaceholder.typicode.com/users/2/comments you would do the following:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users(2).Comments.Get()
```

## Awkward resources

You will come across an API that has a resource that isn't valid C# syntax. To escape invalid C# syntax in a resource use the Resource method for example:

```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

await client.Users(2).Resource("awkward-resource-with-dashes").Get()
```