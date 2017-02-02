nginx should act as transparent proxy.

nginx minio-proxy module should look at proxy_pass config value to determine the S3 server. No other config is required (like access/secret key, endpoint etc)

On GET request, proxy should forward the request to S3 server, S3 server does signature match and responds with the data, but the proxy will not read any data. If `Expect: 100-continue` header can work for this purpose that will be preferable. Once we confirm that S3 server has authenticated, we serve the request from the local cache. However if the local cache is not available then we serve the data from the server and simultaneously cache it so the subsequent request can be served from the cache.

On PUT request, the proxy should forward the stream to the S3 server as well as write the stream to local tmp location. Once the upload is complete the file will be renamed from the tmp location to the cache path.

