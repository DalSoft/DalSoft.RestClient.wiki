## Requests

When using mutable verbs ([Put, Post, Patch](https://github.com/DalSoft/DalSoft.RestClient/wiki/Put,-Post,-Patch)), you pass an object representing the request body, this can be an anonymous or a static object.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

//anonymous object
await client.Users.Post(new {  name="foo", email="foo@bar.com", userId=10 });

//static object
await client.Users.Post(new User { name="foo", email="foo@bar.com" });
``` 
## Responses

The response is deserialized from the content of the response to your request and bound to a dynamic object by default. The dynamic object can be cast to a static object if required see Casting. 

Example usage:
```cs
 dynamic client = new RestClient("http://jsonplaceholder.typicode.com");
 
 var user = await client.Users.Get(1);
 
 Assert.That(user.id, Is.EqualTo(1));
```

The variable user represents a user object with the properties and values returned from GET http://jsonplaceholder.typicode.com/users/1

> Note by default this only works for JSON content

### HttpResponseMessage

The dynamic type has one more trick to make things syntactically convenient - the returned HttpResponseMessage is attached to the dynamic type making it easy to access things like the status code (note you can also cast the result to a HttpResponseMessage too e.g. user as HttpResponseMessage [See Casting](https://github.com/DalSoft/DalSoft.RestClient/wiki/The-Dynamic-Return-Type-and-HttpResponseMessage/#casting)). 

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

var user = await client.Users.Get(1);

Assert.That(user.HttpResponseMessage.StatusCode, Is.EqualTo(HttpStatusCode.OK));
```

> This works for all content, note that the HttpContent is already disposed (see disposing) if you want access the returned content string call ToString().

## Casting

### Implicit casting

DalSoft.RestClient supports implicit casting to a static object type.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

User user = await client.Users.Get(1);
```

For convenience DalSoft.RestClient supports casting to the returned HttpResponseMessage too.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

HttpResponseMessage httpResponseMessage = await client.Users.Get(1);

Assert.That(httpResponseMessage.StatusCode, Is.EqualTo(HttpStatusCode.OK));
```
### Collections

DalSoft.RestClient supports collections either dynamically or as static object types. 

You can iterate over the dynamic type returned from a HTTP method.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

var users = await client.User.Get();

foreach (var user in users)
{

}
```

Using the dynamic type returned you can also access by index.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

var users = await client.Users.Get();

Assert.That(users[0].id, Is.EqualTo(1));
```

The dynamic type returned can be cast to a collection of statically typed objects. DalSoft.RestClient supports deserializing to same types as [Json.NET](http://james.newtonking.com/json/help/index.html?topic=html/SerializationGuide.htm)  IList, IEnumerable, IList<T>, Array, IDictionary, IDictionary<TKey, TValue> etc.

Example usage
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");

List<User> users = await client.Users.Get();
```

### Json.NET
Under the hood DalSoft.RestClient uses Json.NET for serialization, this means you can use all the power of Json.NET to ensure your models are (de)serialized properly.

Example
```cs
public class User
{
  [JsonProperty("phone_number")]
  public string PhoneNumber { get; set; }
}

dynamic restClient = new RestClient("http://jsonplaceholder.typicode.com");

/* http://jsonplaceholder.typicode.com/users/1 
returns response body {phone_number:"+44 12345"}; */
User response = await restClient.Users(1).Put(new User {
PhoneNumber 
});

//PhoneNumber has JsonProperty attribute
Assert.That(response.PhoneNumber, Is.EqualTo("+44 12345"));


```
> You can use Json.NET [Serialization Attributes](http://www.newtonsoft.com/json/help/html/serializationattributes.htm) to control pretty much anything to do with serialization.