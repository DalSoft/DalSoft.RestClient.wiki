These are [DelegatingHandlers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#configuring-the-pipeline) that ship with DalSoft.RestClient, they extend what you can do with DalSoft.RestClient. 

The examples below show how to use them with a directly instantiated RestClient, to use with a RestClient created using [IHttpClientFactory](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#IHttpClientFactory) just replace `new Config()` with  `services.AddRestClient("...") `

## UnitTestHandler
See [Unit Testing](https://github.com/DalSoft/DalSoft.RestClient/wiki/Unit-Testing)

## FormUrlEncodedHandler
The FormUrlEncodedHandler allows you to post using "application/x-www-form-urlencoded" data. To use it simply add it to your Config and set the Content-Type to "application/x-www-form-urlencoded" and use as normal.


```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseFormUrlEncodedHandler();

dynamic restClient = new RestClient("http://jsonplaceholder.typicode.com", config);
var user = new User { name="foo", email="foo@bar.com" };

//PUT name=foo&email=foo@bar.com  http://jsonplaceholder.typicode.com/users/1
var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "application/x-www-form-urlencoded" }})
      .User(1)
      .Put(user);
```

### Simple Array Example

```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseFormUrlEncodedHandler();

dynamic restClient = new RestClient("http://jsonplaceholder.typicode.com", config);
var user = new User { name="foo", emailAddresses=new[] {"foo@bar.com", "x@x.com"} };

//PUT name=foo&emailAddresses=foo@bar.com&emailAddresses=x@x.com  http://jsonplaceholder.typicode.com/users/1
var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "application/x-www-form-urlencoded" }})
      .User(1)
      .Put(user);
```

### Complex Array Example
```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseFormUrlEncodedHandler();

dynamic restClient = new RestClient("http://jsonplaceholder.typicode.com", config);
var users =  new
             {
                user = new[] 
                { 
                   new { FirstName = "George", LastName = "Washington"  }, 
                   new { FirstName = "Abraham", LastName = "Lincoln" } 
                }
            }; 

//POST user%5B0%5D.FirstName=George&user%5B0%5D.LastName=Washington&user%5B1%5D.FirstName=Abraham&user%5B1%5D.LastName=Lincoln  http://jsonplaceholder.typicode.com/users
var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "application/x-www-form-urlencoded" }})
      .Users
      .Post(users);
```
### Nested Object Example
```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseFormUrlEncodedHandler();

dynamic restClient = new RestClient("http://jsonplaceholder.typicode.com", config);
var user = new 
           { 
             user = new { name="foo", email="foo@bar.com" }
           };

//PUT user.name=foo&user.email=foo@bar.com  http://jsonplaceholder.typicode.com/users/1
var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "application/x-www-form-urlencoded" }})
      .User(1)
      .Put(user);
```
## MultipartFormDataHandler

The MultipartFormDataHandler allows you to post using "multipart/form-data" data, which means you can post both form data and files. To use it simply add it to your Config and set the Content-Type to "multipart/form-data" and use as normal. MultipartFormDataHandler works with all mutable verbs (POST, Put and Patch).

### Post a file using a stream

The MultipartFormDataHandler will detect any properties in your Post object that have there values set to stream, it will add it 
them to the "multipart/form-data" request as you would expect.

**Posting multiple files using a stream example**
```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseMultipartFormDataHandler();

dynamic restClient = new RestClient("http://test.com,", config);
Stream stream1 = new FileStream("c:\DalSoft1.jpg", FileMode.Open, FileAccess.Read);
Stream stream2 = new FileStream("c:\DalSoft2.jpg", FileMode.Open, FileAccess.Read);

var multipartData = new 
{ 
      theFile1 = stream1,
      theFile2 = stream2
};

var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "multipart/form-data" }})
      .Post(multipartData);
```

### Post a file using a byte array

The MultipartFormDataHandler will detect any properties in your Post object that have there values set to a byte array, it will add it them to the "multipart/form-data" request as you would expect.

**Posting multiple files using a byte array example**
```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseMultipartFormDataHandler();

dynamic restClient = new RestClient("http://test.com,", config);
var bytes1 = File.ReadAllBytes("c:\DalSoft1.jpg");
var bytes2 = File.ReadAllBytes("c:\DalSoft2.jpg");

var multipartData = new 
{ 
      theFile1 = bytes1,
      theFile2 = bytes2 
};

var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "multipart/form-data" }})
      .Post(multipartData);
```

### Set boundary
Nothing special here - to set the boundary simply add it to the Content-Type as you would normally would.
```cs
var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "multipart/form-data;boundary=\"YOUR-BOUNDARY-HERE\"" }})
      .Post(multipartData);
```

### Set FileName
If you want to add [FileName](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition) to the "multipart/form-data" request, just add a FileName property to your Post object.
```cs
var multipartData = new 
{ 
      myFile = bytes,
      fileName = "DalSoft.jpg"
};

var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "multipart/form-data" }})
      .Post(multipartData);
```

### Mixing file and form data
As you would expect MultipartFormDataHandler supports both file and form data in the same request. This works by just adding the properties you require to Post object as you normally would.

```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseMultipartFormDataHandler();

dynamic restClient = new RestClient("http://test.com,", config);
var bytes = File.ReadAllBytes("c:\DalSoft1.jpg");

var multipartData = new 
{ 
      myFile = bytes,
      Company = "DalSoft",
      Country = "United Kingdom"
};

var result = await client
      .Headers(new Dictionary<string, string> { { "Content-Type", "multipart/form-data" }})
      .Post(multipartData);
```
> Nested objects and simple/complex arrays are supported in exactly the same way as in [FormUrlEncodedHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Plugins/#simple-array-example)

## RetryHandler
See [Retrying Transient Errors](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#retrying-transient-errors)