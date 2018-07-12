Since version 3.0 DalSoft.RestClient supports granular configuration of the underline HttpClient via the Config class and it's Pipeline. 

From version 3.3.0 we support configuration of the HttpClient Pipeline using IHttpClientFactory.

## General Configuration

General config is just done by setting properties on the Config object.

Direct instantiation example:

```cs
var config = new Config
{
   //HttpClient request timeout https://msdn.microsoft.com/en-us/library/system.net.http.httpclient.timeout(v=vs.118).aspx
   Timeout = TimeSpan.FromSeconds(10.0), 
   //HttpClient MaxResponseContentBufferSize https://msdn.microsoft.com/en-us/library/system.net.http.httpclient.maxresponsecontentbuffersize(v=vs.118).aspx
   MaxResponseContentBufferSize = 1000, 
   //Whether to use the DefaultJsonHandler which is added to the beginning of Pipeline by default 
   UseDefaultHandlers = false
};

var restClient = new RestClient("http://jsonplaceholder.typicode.com", config);
```
IHttpClientFactory DI example (usually in Startup.cs):
```cs
services.AddRestClient("http://jsonplaceholder.typicode.com")
   .UseNoDefaultHandlers()
   .HttpClientBuilder.ConfigureHttpClient(client =>
   {
      client.Timeout = TimeSpan.FromMinutes(1);
      client.MaxResponseContentBufferSize = 1000;
   });
```

## HttpClient Configuration using HttpClientHandler

HttpClient configuration is done using a HttpClientHandler, simply create an instance of the HttpClientHandler and pass it in the Config constructor. 

> More information on [HttpClientHandler](https://blogs.msdn.microsoft.com/henrikn/2012/08/07/httpclient-httpclienthandler-and-webrequesthandler-explained/)

Example using a HttpClientHandler to populate cookies from the response to it's CookieContainer:
```cs
var cookieContainer = new CookieContainer();
var httpClientHandler = new HttpClientHandler { CookieContainer = cookieContainer };

dynamic restClient = new RestClient("https://httpbin.org/cookies", new Config(httpClientHandler));
```

IHttpClientFactory DI example (usually in Startup.cs):
```cs
var cookieContainer = new CookieContainer();

services
      .AddRestClient("https://httpbin.org/cookies")
      .UseHttpClientHandler(() => new HttpClientHandler { CookieContainer = cookieContainer });
```

> Note you can only add one HttpClientHandler to the pipeline

### WebRequestHandler
WebRequestHandler is .NET 4.5 full only and is [currently not supported](https://github.com/dotnet/corefx/issues/26223). Use .NET Core 2.1 SocketsHttpHandler instead)

## DalSoft.RestClient Handler Pipeline

The Pipeline is just an easier way to pass [HttpMessageHandlers](https://docs.microsoft.com/en-us/aspnet/web-api/overview/advanced/httpclient-message-handlers) to the underline HttpClient. The examples below are trivial - but you can pretty much do anything with the request and response by using the Pipeline to manage your HttpMessageHandlers. 

> **You can do anything with DalSoft.RestClient that you can with HttpClient usually with less code**

### Default Pipeline
By Default the DefaultJsonHandler is added to the beginning of the Pipeline, this deals with the required headers and serializing the JSON response content to a HttpResponse message.

You can remove the DefaultJsonHandler from the Pipeline by setting UseDefaultHandlers to false.
```cs
var restClient = new RestClient("http://jsonplaceholder.typicode.com", 
                                new Config { UseDefaultHandlers = false });
```

IHttpClientFactory DI example (usually in Startup.cs):
```cs
services.AddRestClient("http://jsonplaceholder.typicode.com")
   .UseNoDefaultHandlers();
```

### Configuring the Pipeline 

#### Using DelegatingHandlers
Simply pass one or more DelegatingHandlers to the Config constructor.

This example uses two DelegatingHandlers to add headers to the request:
```cs
public class MyHandler1 : DelegatingHandler
{
   protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken token)
   {
      request.Headers.Add("TestHandlerHeader1", "TestHandler1");     
      return await base.SendAsync(request, token); //Call next handler in pipeline
   }
}

public class MyHandler2 : DelegatingHandler
{
   protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken token)
   {
      request.Headers.Add("TestHandlerHeader2", "TestHandler2");     
      return await base.SendAsync(request, token); //Call next handler in pipeline
   }
}

var restClient = new RestClient("http://jsonplaceholder.typicode.com", 
                                new Config(new MyHandler1(), new MyHandler2()));

//Or IHttpClientFactory DI example (usually in Startup.cs):
services
      .AddRestClient("http://jsonplaceholder.typicode.com")
      .UseHandler(() => new MyHandler1())
      .UseHandler(() => new MyHandler2());
```

> Note the Config constructor accepts DelegatingHandlers, HttpMessageHandlers and one HttpClientHandler.

#### Using Func<>'s
Simply pass one or more Func<>'s to the Config constructor.

This example uses two Func<>'s to add headers to the request:
```cs
dynamic restClient = new RestClient("http://headers.jsontest.com/", 
new Config
(
  async (request, token, next) =>
  {
      request.Headers.Add("TestHandlerHeader1", "TestHandler1");
      return await next(request, token); //Call next handler in pipeline
  }, 
  async (request, token, next) =>
  {
      request.Headers.Add("TestHandlerHeader2", "TestHandler2");
      return await next(request, token); //Call next handler in pipeline
  }
));
```

Using IHttpClientFactory DI example (usually in Startup.cs):
```cs
services
      .AddRestClient("http://headers.jsontest.com/")
      .UseHandler(async (request, token, next) =>
      {
            request.Headers.Add("TestHandlerHeader1", "TestHandler1");
            return await next(request, token); //Call next handler in pipeline
      })
      .UseHandler(async (request, token, next) =>
      {
            request.Headers.Add("TestHandlerHeader2", "TestHandler2");
            return await next(request, token); //Call next handler in pipeline
      });
```

#### Mixing Func<>'s and DelegatingHandlers
Use the DelegatingHandlerWrapper if you need to mix Func<>'s and DelegatingHandlers.

Example:
```cs
dynamic restClient = new RestClient("http://headers.jsontest.com/", 
new Config
(
  new MyHandler1(), 
  new DelegatingHandlerWrapper(async (request, token, next) =>
  {
      request.Headers.Add("TestHandlerHeader2", "TestHandler2");
      return await next(request, token); //Call next handler in pipeline
  })
));
```
Using IHttpClientFactory DI example (usually in Startup.cs):
```cs
services
      .AddRestClient("http://headers.jsontest.com/")
      .UseHandler(()=> new MyHandler1())
      .UseHandler(async (request, token, next) =>
      {
            request.Headers.Add("TestHandlerHeader2", "TestHandler2");
            return await next(request, token); //Call next handler in pipeline
      });
```


#### Fluently Using PipelineExtensions
I've created extension methods to make managing the pipeline look a bit prettier.

Example:
```cs
var config = new Config() //Build a pipeline using extension methods
                    .UseHttpClientHandler(new HttpClientHandler())
                    .UseHandler((request, token, next) => next(request, token))
                    .UseHandler(new UnitTestHandler())
                    .UseUnitTestHandler(request => { })
                    .UseUnitTestHandler(request => new HttpResponseMessage());

dynamic restClient = new RestClient("http://headers.jsontest.com/", config);
```
Using IHttpClientFactory DI example (usually in Startup.cs):
```cs
services
      .AddRestClient("http://headers.jsontest.com/")
      .UseHttpClientHandler(() => new HttpClientHandler())
      .UseHandler((request, token, next) => next(request, token))
      .UseHandler(()=>new UnitTestHandler())
      .UseUnitTestHandler(request => { })
      .UseUnitTestHandler(request => new HttpResponseMessage());
```
> Note IHttpClientFactory only uses extension methods for it's HttpClient pipeline configuration

### Getting the Request Content as an Object in a Handler
Use the HttpRequestMessage extension method GetContent() to get the object that was passed in the body of the request, for example restClient.Users.Post(new User{ id = 1 })

Example:
```cs
public class MyHandler1 : DelegatingHandler
{
   protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken token)
   {
      var content = request.GetContent();
      request.Content = new StringContent(JsonConvert.SerializeObject(content));   
      
      return await base.SendAsync(request, token); //Call next handler in pipeline
   }
}
```

> GetContent() can return null
