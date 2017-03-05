DalSoft.RestClient is setup by default with accept and content headers for JSON. You can add/override the default headers by providing a Dictionary<string,string> to the constructor, the key is a string representing the header field for example "Accept", and the value is a string representing the header field value for example "application/json".

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com", new Dictionary<string, string> { { "Accept", "text/html" } });
```
You can add/override the default headers via the DefaultHeaders property too.

Example usage:
```cs
dynamic client = new RestClient("http://headers.jsontest.com/");

client.DefaultRequestHeaders.Add("Accept", "application/json");
```

> **In the near feature the DefaultHeaders property will be read only - therefore it is strongly recommended** that you overwrite the DefaultHeaders, by passing a Dictionary<string,string> as second parameter of a [http verb](https://github.com/DalSoft/DalSoft.RestClient/wiki/Get,-Delete,-Head) example: 
new RestClient("http://jsonplaceholder.typicode.com").User.Get(1, new Dictionary<string, string> { { "Accept", "text/html" } });`