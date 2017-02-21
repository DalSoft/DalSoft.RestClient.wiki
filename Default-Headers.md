> **Please read guidance on Default Headers first**

DalSoft.RestClient is setup by default with accept and content headers for JSON. You can add/override the default headers by providing a Dictionary<string,string> to the constructor, the key is a string representing the header field for example "Accept", and the value is a string representing the header field value for example "application/json".

Example usage:
```cs
dynamic client = new RestClient("http://jsonplaceholder.typicode.com", { "Accept", "application/json" });
```
You can add/override the default headers via the DefaultHeaders property too.

Example usage:
```cs
dynamic client = new RestClient("http://headers.jsontest.com/");

client.DefaultRequestHeaders.Add("Accept", "application/json");
```
