These are [DelegatingHandlers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#configuring-the-pipeline) that ship with DalSoft.RestClient, they extend what you can do with DalSoft.RestClient.

### UnitTestHandler
See [Unit Testing](https://github.com/DalSoft/DalSoft.RestClient/wiki/Unit-Testing)

### FormUrlEncodedHandler
The FormUrlEncodedHandler allows you to post using "application/x-www-form-urlencoded" data. To use it simply add it to your Config and set the Content-Type to "application/x-www-form-urlencoded" and use as normal.


```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseFormUrlEncodedHandler();

dynamic restClient = new RestClient("http://jsonplaceholder.typicode.com", config);
var user = new User new { name="foo", email="foo@bar.com" };

//PUT { "name":"foo", "email":"foo@bar.com" }  http://jsonplaceholder.typicode.com/users/1
var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "application/x-www-form-urlencoded" }})
      .User(1)
      .Put(user)
```




