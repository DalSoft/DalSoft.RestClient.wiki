DalSoft.RestClient is biased towards RESTFul API's returning JSON - by default if you don't provide Accept and Content-Type headers then they are set to `application/json`. However you can use DalSoft.RestClient to access anything, the only difference is implicit casting isn't supported (without configuring a [Pipeline](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline)).

Example usage:
```cs
dynamic google = new RestClient("https://www.google.com", new Dictionary<string, string>{ {"accept", "text/html"} });

var result = await google.News.Get();

Assert.That(result.HttpResponseMessage.StatusCode, Is.EqualTo(HttpStatusCode.OK));
Assert.That(result.ToString(), Is.StringContaining("Top Stories"));
```

> This is a trivial example if you configure a [Pipeline](https://github.com/DalSoft/DalSoft.RestClient/wiki/Configuration,-Plugins-and-Pipeline) you can pretty much do anything with DalSoft.RestClient.

## Posting forms
See [FormUrlEncodedHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Plugins#formurlencodedhandler)

## Posting files
See [MultipartFormdDataHandler](https://github.com/DalSoft/DalSoft.RestClient/wiki/Available-Plugins#multipartformdatahandler)