Put, Post and Patch perform a HTTP action on a resource, they take two parameters both are optional, first parameter is an object (can be a anonymous type or a static object type) representing the data you want to submit, second parameter is a Dictionary<string,string> the key is a string representing the header field for example "Content-Type", and the value is a string representing the header field value for example "application/json".

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

var user = new {  name="foo", email="foo@bar.com", userId=10 }; 

//POST { "name":"foo", "email":"foo@bar.com", "userId":10 } http://jsonplaceholder.typicode.com/users
await client.Users.Post(user, new Dictionary<string, string> {{ "Accept", "application/json" }});
```

```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

var user = new User new { name="foo", email="foo@bar.com" };

//PUT { "name":"foo", "email":"foo@bar.com" }  http://jsonplaceholder.typicode.com/users/1
var result = await client.User(1).Put(user);
```

```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

var user = new User new { name="foo", email="foo@bar.com" };

//PATCH{ "name":"foo", "email":"foo@bar.com" }  http://jsonplaceholder.typicode.com/users/1
var result = await client.User(1).Patch(user);
```

> You can find more usage examples in the DalSoft.RestClient.Test.Unit and DalSoft.RestClient.Test.Integration projects.