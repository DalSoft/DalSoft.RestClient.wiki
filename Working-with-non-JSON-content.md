By default DalSoft.RestClient is biased towards RESTFul API's returning JSON. However you can use DalSoft.RestClient to access anything, the only difference is implicit casting isn't supported (without configuring a Pipeline).

Example usage:
```cs
dynamic google = new RestClient("https://www.google.com", new Dictionary<string, string>{ {"accept", "text/html"} });

var result = await google.News.Get();

Assert.That(result.HttpResponseMessage.StatusCode, Is.EqualTo(HttpStatusCode.OK));
Assert.That(result.ToString(), Is.StringContaining("Top Stories"));
```

> This is a trivial example if you configure a Pipeline you can pretty much do anything with DalSoft.RestClient.