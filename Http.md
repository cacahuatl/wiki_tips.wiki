## HttpClient
```c#
            var Client = new HttpClient
            {
                BaseAddress = new Uri(Configuration["baseUrl"])
            };
            Client.DefaultRequestHeaders.Accept.Clear();
            Client.DefaultRequestHeaders.Accept.Add(
                new MediaTypeWithQualityHeaderValue("application/json"));
```

## Get Access Token - example request

```c#
            var response = Client.PostAsync("https://login.microsoftonline.com/xxx.onmicrosoft.com/oauth2/token",
                new FormUrlEncodedContent(new[]
            {
                new KeyValuePair<string, string>("grant_type", "client_credentials"),
                new KeyValuePair<string, string>("client_id", clientId),
                new KeyValuePair<string, string>("client_secret", clientSecret),
                new KeyValuePair<string, string>("resource", signingServiceApplicationId),
            })).Result;

            response.EnsureSuccessStatusCode();

            var body = response.Content.ReadAsStringAsync().Result;
            string accessToken = QueryHelpers.ParseQuery(body)["access_token"];
```

## Parse Http response and get single key value
```c#
var body = response.Content.ReadAsStringAsync().Result;
string parsedSignatureFromBody = JObject.Parse(body)["signature"].ToString();
```


## Why we dispose HttpClient
read from this and write it [google search about http connection pool](https://www.google.com/search?q=httpclient+connection+pool&rlz=1C1GCEU_plPL863PL863&oq=httpclient+connecti&aqs=chrome.1.69i57j0l5.4679j0j7&sourceid=chrome&ie=UTF-8)
