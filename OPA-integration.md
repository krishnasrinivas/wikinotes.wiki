As detailed in https://www.openpolicyagent.org/docs/http-api-authorization.html, Minio will make a POST request to https://opaserver/v1/data/httpapi/authz with the details of the S3-client request to see if the request should be allowed or not.

The POST body will be:
```
    "input": {
        "client_id": "DSJFO923jsfksdsd",
        "bucket": "testbucket",
        "object": "testobject",
        "action": "s3:PutObject",
        "SourceIP": 192.168.0.1,
        "headers": {....},
    }
```

The OPA server will respond if the request should be allowed or not.
Response:
```
{
    "allow": true
}
```

Minio server's config.json will have OPA related configuration as:
```
    "access-policy" : {
         "authentication": "opa-auth-token",
         "endpoint": "https://opaserver/v1/data/httpapi/authz"
    }
```




