Welcome to the koi-clj wiki!

## Running koi-clj locally

This can be done in 2 ways:

* Using Docker:

` docker run --network="host" --env AGENT_URL='http://localhost:8090' -p 8191:8191 koi-clj`

(Assuming Surfer is running locally on port 8090, this runs koi-clj at port 8191).

* Using `lein`

Run `lein ring server` , which will open a default port at 3000. 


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