## Implicit casting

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
## Collections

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

## Json.NET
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
User response = await restClient.Users(1).Get();

//PhoneNumber has JsonProperty attribute
Assert.That(response.PhoneNumber, Is.EqualTo(user.phone_number));
```
