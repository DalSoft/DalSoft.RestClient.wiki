## New in Version 3.3.0 IHttpClientFactory Goodness!

In version 3.3.0 we added support for .NET Core's 2.1 [IHttpClientFactory](https://www.stevejgordon.co.uk/introduction-to-httpclientfactory-aspnetcore). 

First register your RestClient as a service in Startup.cs.
```cs
public class Startup
{
   public void ConfigureServices(IServiceCollection services)
   {
      services.AddRestClient("https://api.github.com");
   }
}
```

Then inject `IRestClientFactory` into your controller, which is how we support IHttpClientFactory.
```cs
public class GitHubController : Controller
{
   private readonly IRestClientFactory _restClientFactory;
        
   public GitHubController(IRestClientFactory restClientFactory)
   {
      _restClientFactory = restClientFactory;
   }

   [Route("github/users/dalsoft"), HttpGet]
   public async Task<List<Repository>> CreateClient()
   {
      dynamic restClient = _restClientFactory.CreateClient();
            
      var repositories = await restClient.users.dalsoft.repos.Get();
            
      return repositories;
   }        
}
```

See [IHttpClientFactory](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#ihttpclientfactory) for more examples and details on our IHttpClientFactory support.

## Everything You Need To Know

* [Getting Started](https://github.com/DalSoft/DalSoft.RestClient/wiki/Getting-Started)

* [Supported Platforms](https://github.com/DalSoft/DalSoft.RestClient/wiki/Supported-Platforms)

* [How to Access Resources](https://github.com/DalSoft/DalSoft.RestClient/wiki/How-to-Access-Resources)

* [Get, Delete, Head](https://github.com/DalSoft/DalSoft.RestClient/wiki/Get,-Delete,-Head)

* [Query Strings](https://github.com/DalSoft/DalSoft.RestClient/wiki/Query-Strings)

* [Put, Post, Patch](https://github.com/DalSoft/DalSoft.RestClient/wiki/Put,-Post,-Patch)

* [Headers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Headers)
  * [Default Headers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Headers#default-headers)
    * [Breaking Change Since Version 3.1](https://github.com/DalSoft/DalSoft.RestClient/wiki/Headers#breaking-change-since-version-31)
  * [Per Request Headers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Headers#per-request-headers)

* [Dynamic Binding](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding)
  * [Requests](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding#requests)
  * [Responses](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding#responses)
  * [HttpResponseMessage](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding#httpresponsemessage)
  * [Casting](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding#casting)
    * [Implicit casting](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding#implicit-casting)
    * [Collections](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding#collections)
    * [Mapping your models using Json.NET](https://github.com/DalSoft/DalSoft.RestClient/wiki/Dynamic-Binding#mapping-your-models-using-jsonnet)

**Advanced**
* [Working with non JSON content](https://github.com/DalSoft/DalSoft.RestClient/wiki/Working-with-non-JSON-content)
  * [Posting forms](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Plugins#formurlencodedhandler)
  * [Posting files](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Plugins#multipartformdatahandler)

* [Guidance](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance)
  * [Disposing](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#disposing)
  * [IHttpClientFactory](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#ihttpclientfactory)
  * [Retrying Transient Errors](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance/#retrying-transient-errors)  
  * [Synchronous Usage](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#synchronous-usage)

* [Configuration, Handlers and Pipeline](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Handlers-and-Pipeline)
  * [General Configuration](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#general-configuration)
  * [HttpClient Configuration using HttpClientHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#httpclient-configuration-using-httpclienthandler)
    * [WebRequestHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#webrequesthandler)
  * [DalSoft.RestClient Pipeline](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#dalsoftrestclient-pipeline)
  * [Configuring the Pipeline](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#configuring-the-pipeline)
    * [Using DelegatingHandlers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#using-delegatinghandlers)
    * [Using Func<>'s](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#using-funcs)
    * [Mixing Func<>'s and DelegatingHandlers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#mixing-funcs-and-delegatinghandlers)
    * [Fluently Using PipelineExtensions](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#fluently-using-pipelineextensions)
  * [Getting the Request Content as an Object in a Handler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline#getting-the-request-content-as-an-object-in-a-handler)

* [Available Handlers](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Handlers)
  * [UnitTestHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Handlers#unittesthandler)
  * [FormUrlEncodedHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Handlers#formurlencodedhandler)
  * [MultipartFormDataHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Handlers#multipartformdatahandler)
  * [RetryHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Handlers#retryhandler)

* [Unit Testing](https://github.com/DalSoft/DalSoft.RestClient/wiki/Unit-Testing)