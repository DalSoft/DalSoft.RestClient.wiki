DalSoft.RestClient wraps System.Net.Http.HttpClient, DalSoft.RestClient like HttpClient is designed to created once per the lifetime of your application. If you using Dependency Injection it is safe to (and is recommended) to inject DalSoft.RestClient as a singleton.

DalSoft.RestClient is thread safe and performs best as a singleton because HttpClient is able to reuse sockets, you can read more in depth analysis of how this works in this [post](https://aspnetmonsters.com/2016/08/2016-08-27-httpclientwrong/).

## Disposing

The HttpContent object is disposed for you, so trying to read the Content stream ReadAsStringAsync() etc will throw an exception. You can access the returned content as a string by calling ToString(). 

Disposing of RestClient and therefore the underline HttpClient is left up to you. [The general advise is to create one instance for the lifetime of your application](http://aspnetmonsters.com/2016/08/2016-08-27-httpclientwrong/) as the RestClient and HttpClient it wraps are generally stateless and reusable across multiple calls.

## Synchronous usage

The HTTP methods don't support synchronous usage but as they return a Task you can just call Result.

Example usage:
```cs
dynamic client = new RestClient(BaseUri);
client.Posts(1).Get().Result;
```