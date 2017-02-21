The dynamic return type from a HTTP method is a type deserialized from the content of the response to your request. 

Example usage:
```cs
 dynamic client = new RestClient("http://jsonplaceholder.typicode.com");
 
 var user = await client.Users.Get(1);
 
 Assert.That(user.id, Is.EqualTo(1));
```

The variable user represents a user object with the properties and values returned from GET http://jsonplaceholder.typicode.com/users/1

> Note by default this only works for JSON content

The dynamic type has one more trick to make things syntactically convenient - the returned HttpResponseMessage is attached to the dynamic type making it easy to access things like the status code (note you can also cast the result to a HttpResponseMessage too e.g. user as HttpResponseMessage [See Casting](https://github.com/DalSoft/DalSoft.RestClient/wiki/9.-Casting)). 

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

var user = await client.Users.Get(1);

Assert.That(user.HttpResponseMessage.StatusCode, Is.EqualTo(HttpStatusCode.OK));
```

> This works for all content, note that the HttpContent is already disposed (see disposing) if you want access the returned content string call ToString().
