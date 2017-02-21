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

Example using HttpClientHandler to populate cookies from the response to it's CookieContainer:
```cs
var cookieContainer = new CookieContainer();
var httpClientHandler = new HttpClientHandler { CookieContainer = cookieContainer };

dynamic restClient = new RestClient("https://httpbin.org/cookies", new Config(httpClientHandler));
```

> Note you can only add one HttpClientHandler to the pipeline

### WebRequestHandler
WebRequestHandler is .NET 4.5 full only and is [currently not supported](https://github.com/DalSoft/DalSoft.RestClient/issues/21).

## DalSoft.RestClient Pipeline

The Pipeline is just an easier way to pass [HttpMessageHandlers](https://docs.microsoft.com/en-us/aspnet/web-api/overview/advanced/httpclient-message-handlers) to the underline HttpClient. The examples below are trivial but you can pretty much do anything with the request and response by using the Pipeline to manage your HttpMessageHandlers.

### Default Pipeline
By Default DefaultJsonHandler is added to the beginning of the Pipeline, this deals with required headers and serializing the JSON response content to the HttpResponse message.

You can remove the DefaultJsonHandler from the Pipeline by setting UseDefaultHandlers to false.
```cs
var restClient = new RestClient("http://jsonplaceholder.typicode.com", 
                                new Config { UseDefaultHandlers = false });
```
### Configuring the Pipeline 

#### Using DelegatingHandlers
Simply pass one or more DelegatingHandlers to the Config constructor.

This example using two DelegatingHandlers to add headers to the request.
```cs
public class MyHandler1 : DelegatingHandler
{
   protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, token cancellationToken)
   {
      request.Headers.Add("TestHandlerHeader1", "TestHandler1");     
      return await base.SendAsync(request, token);
   }
}

public class MyHandler2 : DelegatingHandler
{
   protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, token cancellationToken)
   {
      request.Headers.Add("TestHandlerHeader2", "TestHandler2");     
      return await base.SendAsync(request, token);
   }
}

var restClient = new RestClient("http://jsonplaceholder.typicode.com", 
                                new Config(new MyHandler1(), new MyHandler2()));
```

> Note the Config constructor accepts DelegatingHandlers, HttpMessageHandlers and HttpClientHandlers.


Funcs
Delegating handlers

Mixing funcs and Delegating handlers

Fluently

### Getting the Request Content Object in a Handler

## Available Plugins (DelegatingHandlers that ship with DalSoft.RestClient)

## Pull Request your plugins
Completely extendable using