DalSoft.RestClient is a wrapper over System.Net.Http.HttpClient, therefore if your using Dependency Injection it is recommended to use [IHttpClientFactory](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#IHttpClientFactory).

DalSoft.RestClient is thread safe and performs best using  [IHttpClientFactory](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#IHttpClientFactory) because HttpClient is able to reuse sockets, you can read this [post](https://www.stevejgordon.co.uk/introduction-to-httpclientfactory-aspnetcore) for a more in depth analysis of how this works in this 

It is recommended that you use the [RetryHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance/#retrying-transient-errors) to retry transient errors.

## Disposing

The HttpContent object is disposed for you, so trying to read the Content stream ReadAsStringAsync() etc will throw an exception. You can access the returned content as a string by calling ToString(). 

Disposing of RestClient and therefore the underline HttpClient is left up to you. [The general advise is to create one instance for the lifetime of your application](http://aspnetmonsters.com/2016/08/2016-08-27-httpclientwrong/) as the RestClient and HttpClient it wraps are generally stateless and reusable across multiple calls.

**Since version 3.3.0 you have better control over the underline HttpClient using [IHttpClientFactory](https://github.com/DalSoft/DalSoft.RestClient/wiki/Guidance#IHttpClientFactory), which is how I recommend you use instantiate the RestClient.**

## IHttpClientFactory

From version 3.3.0 you can use .NET Core's 2.1 IHttpClientFactory to create and manage the lifetime of the RestClient and the underline HttpClient.

After reading the Disposing section you may be inclined to think that scoping the RestClient as Singleton would be the best way to go, and for the most part you would be right. You would avoid the the dreaded socket exhaustion, however you might get an issue with DNS updates which is a real issue if you are load balancing or have cloud managed services.

Knowing this limitation and realising that HttpClient's are being used more from servers because of microservices, the .NET Core team have come up with IHttpClientFactory. 

Before reading further if you don't know about IHttpClientFactory, read @stevejgordon [excellent blog post on IHttpClientFactory](https://www.stevejgordon.co.uk/introduction-to-httpclientfactory-aspnetcore).

DalSoft.RestClient support for IHttpClientFactory is very similar to .NET Core's so you should feel at home using it if you've used .NET Core's IHttpClientFactory. The extra guidance I would give is set the handlerLifetime value higher if your Network configuration would allow it, 10 minutes is my go to. The default is safe but a shorter lived pool will come with a performance penalty. 

First register your RestClient as a service in Startup.cs. This is the simplest version if you only need one RestClient.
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

If you need to support multiple RestClient's use a named client.
Register your named RestClient as a service in Startup.cs
```cs
public class Startup
{
   public void ConfigureServices(IServiceCollection services)
   {
      services.AddRestClient("MyNamedGitHubClient", "https://api.github.com/orgs/");
   }
}
```

Then inject `IRestClientFactory` into your controller, which is how we support IHttpClientFactory and call CreateClient passing the name of your client.
```cs
public class GitHubController : Controller
{
   private readonly IRestClientFactory _restClientFactory;
        
   public GitHubController(IRestClientFactory restClientFactory)
   {
      _restClientFactory = restClientFactory;
   }

   [Route("github/orgs/dotnet/repos"), HttpGet]
   public async Task<List<Repository>> CreateClient()
   {
      dynamic restClient = _restClientFactory.CreateClient("MyNamedGitHubClient"); //Get Client by name
      
      var repositories = await restClient.dotnet.repos.Get();
            
      return repositories;
   }        
}
```

You can configure the HttpClient that the RestClient uses in the same way you would if you were using HttpClientFactory, via the `HttpClientBuilder` property.
```cs
public class Startup
{
   public void ConfigureServices(IServiceCollection services)
   {
      services.AddRestClient("MyNamedGitHubClient", "https://api.github.com/orgs/")
                .HttpClientBuilder.ConfigureHttpClient(client =>
                {
                    client.Timeout = TimeSpan.FromMinutes(1);
                });
   }
}
```

You can also use `HttpClientBuilder` to configure the HandlerLifetime, again in the same way you would if you were using HttpClientFactory.
```cs
public class Startup
{
   public void ConfigureServices(IServiceCollection services)
   {
      services.AddRestClient("MyNamedGitHubClient", "https://api.github.com/orgs/")
                .HttpClientBuilder.SetHandlerLifetime(TimeSpan.FromMinutes(10));
   }
}
```

Using `HttpClientBuilder` you can also add Handlers directly to the HttpClient.
```cs
public class Startup
{
   public void ConfigureServices(IServiceCollection services)
   {
      services.AddRestClient("MyNamedGitHubClient", "https://api.github.com/orgs/")
                .HttpClientBuilder.AddHttpMessageHandler(() => new RetryHandler());
   }
}
```

Although because you are using RestClient it is cleaner and easier to use the correct RestClient extension methods.
```cs
public class Startup
{
   public void ConfigureServices(IServiceCollection services)
   {
      services.AddRestClient("MyNamedGitHubClient", "https://api.github.com/orgs/")
                .UseRetryHandler();
   }
}
```

## Retrying Transient Errors
By default DalSoft.RestClient doesn't retry transient errors, however you can configure the RetryHandler in your pipeline to retry transient errors.

The RetryHandler will retry a request if a transient fault occurs this could be DNS / host timeout etc or any status code > 500 e.g. Internal Server Error or Gateway Timeout. Both exponential and linear retry strategies are supported.

You configure the RetryHandler in your pipeline using the UseRetryHandler() extension method
```cs
var config = new Config()
   .UseRetryHandler
   (
     maxRetries:4, 
     waitToRetryInSeconds:2, 
     maxWaitToRetryInSeconds: 10, 
     backOffStrategy: RetryHandler.BackOffStrategy.Exponential
   );

dynamic client = new RestClient("http://jsonplaceholder.typicode.com", config);
```

**maxRetries** How many times to retry the request if a transient fault occurs (this includes the first request).

**waitToRetryInSeconds** Sets the amount of seconds to wait between requests. If your backOffStrategy is linear the RetryHandler will just wait and retry after this time. If your backOffStrategy is Exponential then the RetryHandler will back off exponentially on each retry - in this example that would be 2, 4, 8... seconds.

**maxWaitToRetryInSeconds** The maximum amount of seconds to wait before retrying. In our example the 4th retry should wait for 16 seconds, however because maxWaitToRetryInSeconds is set to 10 it will wait 10 seconds.

**backOffStrategy** Can be `RetryHandler.BackOffStrategy.Exponential` or `RetryHandler.BackOffStrategy.Linear`

You can also use the UseRetryHandler() extension method with no parameters
```cs
var config = new Config().UseRetryHandler();

dynamic client = new RestClient("http://jsonplaceholder.typicode.com", config);
```

This sets a Exponential BackOffStrategy with maxRetries set to 3, waitToRetryInSeconds set to 1.44 and maxWaitToRetryInSeconds set to 10. This is optimum and safe for most use cases including Azure.

> RetryHandler should work well for most use cases, if you have more complex requirements write your own [Handler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline) using a library such as [Polly](http://www.thepollyproject.org/). Feel free to copy how I catch [transient exceptions](https://github.com/DalSoft/DalSoft.RestClient/blob/master/DalSoft.RestClient/Handlers/RetryHandler.cs).

## Synchronous usage

The HTTP methods don't support synchronous usage but as they return a Task you can just call Result.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");
client.Users(1).Get().Result;
```