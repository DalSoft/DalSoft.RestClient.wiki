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

> Note you can only one DefaultJsonHandler to the pipeline

## WebRequestHandler
WebRequestHandler is .NET 4.5 full only and is [currently not supported](https://github.com/DalSoft/DalSoft.RestClient/issues/21).

## DalSoft.RestClient Pipeline

DefaultJsonHandler added to begin
https://docs.microsoft.com/en-us/aspnet/web-api/overview/advanced/httpclient-message-handlers
Is a better way to config httpclient-message-handlers which allows you to to manage the request and response pipleline.

Funcs
Delegating handlers

Mixing funcs and Delegating handlers

Fluently

## Available Plugins (DelegatingHandlers that ship with DalSoft.RestClient)

## Pull Request your plugins
Completely extendable using