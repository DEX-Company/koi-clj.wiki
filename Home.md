Welcome to the koi-clj wiki!

Examples of invoke:

- Hashing

`{"operation": "hashing",
 "params": {"input-file" :
                        { "asset-did" : "1234567890123456789012345678901234567890123456789012345678901234",
                         "service-agreement-id" :  "1234567890123456789012345678901234567890123456789012345678901234"}}}`


- OpenRefine
```json
{"operation": "openrefine", 
"params": {"csv" : 
{ "asset-did" : "1234567890123456789012345678901234567890123456789012345678901234",
 "service-agreement-id" : "1234567890123456789012345678901234567890123456789012345678901234",
"asset-url": 
"https://gist.githubusercontent.com/curran/a08a1080b88344b0c8a7/raw/d546eaee765268bf2f487608c537c05e22e4b221/iris.csv"}}}

```