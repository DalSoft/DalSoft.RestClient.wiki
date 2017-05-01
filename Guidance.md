DalSoft.RestClient wraps System.Net.Http.HttpClient, DalSoft.RestClient like HttpClient is designed to created once per the lifetime of your application. If you using Dependency Injection it is safe to (and is recommended) to inject DalSoft.RestClient as a singleton.

DalSoft.RestClient is thread safe and performs best as a singleton because HttpClient is able to reuse sockets, you can read more in depth analysis of how this works in this [post](https://aspnetmonsters.com/2016/08/2016-08-27-httpclientwrong/).

It is recommended that you use the [RetryHandler]() to retry transient errors.

## Disposing

The HttpContent object is disposed for you, so trying to read the Content stream ReadAsStringAsync() etc will throw an exception. You can access the returned content as a string by calling ToString(). 

Disposing of RestClient and therefore the underline HttpClient is left up to you. [The general advise is to create one instance for the lifetime of your application](http://aspnetmonsters.com/2016/08/2016-08-27-httpclientwrong/) as the RestClient and HttpClient it wraps are generally stateless and reusable across multiple calls.

## Synchronous usage

The HTTP methods don't support synchronous usage but as they return a Task you can just call Result.

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com");
client.Users(1).Get().Result;
```
## Retrying Transient Errors
By default DalSoft.RestClient doesn't retry transient errors, however you can config the RetryHandler in your pipeline to retry transient errors.

The RetryHandler will retry a request if a transient fault occurs this could be DNS / host timeout etc or any status code > 500 e.g. Internal Server Error or Gateway Timeout. Both exponential and linear retry strategies are supported.

You configure the RetryHandler in your pipeline using the UseRetryHandler() pipeline extension method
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

**waitToRetryInSeconds** set the amount of seconds to wait between requests. If your backOffStrategy is linear the RetryHandler will just wait and retry after this time. If your backOffStrategy is Exponential then this will grow exponentially on each retry, in this example 2, 4, 8... seconds.

**maxWaitToRetryInSeconds** The maximum amount of seconds to wait before retrying. In our example the 4th retry should wait for 16 seconds, however because maxWaitToRetryInSeconds is set to 10 it will wait 10 seconds.

**backOffStrategy** Can be RetryHandler.BackOffStrategy.Exponential or RetryHandler.BackOffStrategy.Linear

You can also use the UseRetryHandler() pipeline extension method with no parameters
```cs
var config = new Config().UseRetryHandler();

dynamic client = new RestClient("http://jsonplaceholder.typicode.com", config);
```

