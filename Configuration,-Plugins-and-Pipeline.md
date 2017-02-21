Since version 3.0 DalSoft.RestClient supports granular configuration of the underline HttpClient via the Config class and it's Pipeline.

## General Configuration

General config is just done by setting properties on the Config object.

Example:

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

## HttpClient Configuration using HttpClientHandler

HttpClient is done using HttpClientHandler, simply create a instance of the HttpClientHandler and pass it the Config constructor. 

> More information on [HttpClientHandler](https://blogs.msdn.microsoft.com/henrikn/2012/08/07/httpclient-httpclienthandler-and-webrequesthandler-explained/)

Example:
```cs
var cookieContainer = new CookieContainer();
var httpClientHandler = new HttpClientHandler { CookieContainer = cookieContainer };

dynamic restClient = new RestClient("https://httpbin.org/cookies/set?testcookie1=darran1",  new Config
(
  httpClientHandler,
  new DelegatingHandlerWrapper(async (request, token, next) =>
  {
     request.RequestUri = new Uri(request.RequestUri + "&testcookie2=darran2");
     return await next(request, token);
   }),
   new DelegatingHandlerWrapper(async (request, token, next) =>
   {
      request.RequestUri = new Uri(request.RequestUri + "&testcookie3=darran3"); 
       return await next(request, token);
    })
));

await restClient.Get();

Assert.That(cookieContainer.GetCookies(new Uri("https://httpbin.org"))["testcookie1"]?.Value, Is.EqualTo("darran1"));
Assert.That(cookieContainer.GetCookies(new Uri("https://httpbin.org"))["testcookie2"]?.Value, Is.EqualTo("darran2"));
Assert.That(cookieContainer.GetCookies(new Uri("https://httpbin.org"))["testcookie3"]?.Value, Is.EqualTo("darran3"));
```

> Note you can only one HttpClientHandler to the pipeline

### WebRequestHandler
WebRequestHandler is .NET 4.5 full only and is [currently not supported](https://github.com/DalSoft/DalSoft.RestClient/issues/21).

## DalSoft.RestClient Pipeline

The Pipeline is just an easier way to pass [HttpMessageHandlers](https://docs.microsoft.com/en-us/aspnet/web-api/overview/advanced/httpclient-message-handlers) to the underline HttpClient. The examples below are trivial but using the Pipeline to manage your HttpMessageHandlers, you can pretty much do anything with the request and response.

### Default Pipeline
By Default DefaultJsonHandler is added to the beginning of the Pipeline, this deals with headers and serializing the response content to the HttpResponse message.

You can remove the DefaultJsonHandler from the Pipeline by setting UseDefaultHandlers to false.
```cs
var restClient = new RestClient("http://jsonplaceholder.typicode.com", 
                                new Config { UseDefaultHandlers = false });
```

Funcs
Delegating handlers

Mixing funcs and Delegating handlers

Fluently

### Getting the Request Content Object in a Handler

## Available Plugins (DelegatingHandlers that ship with DalSoft.RestClient)

## Pull Request your plugins
Completely extendable using