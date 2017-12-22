

```
{
  "name": "aws-sdk-ruby",
  "function": "makeBucket(bucket_name)",
  "args": {
    "bucket_name": "3586a540fa83"
  },
  "duration": 2595.9,
  "error": "We encountered an internal error, please try again.",
  "status": "FAIL"
}
```

Azure had returned "Container is still being deleted" We need to add sleep() in the test case before creating a previously deleted bucket


```
{
  "alert": "",
  "args": {},
  "duration": 458,
  "error": "A header you provided implies functionality that is not implemented",
  "function": "testFunctionalV2()",
  "message": "SetBucketPolicy failed",
  "name": "minio-go",
  "status": "fail"
}
```

Test should not fail for not-implemented error

```
{
  "name": "minio-java",
  "function": "presignedPostPolicy(PostPolicy policy)",
  "duration": 543,
  "status": "FAIL",
  "error": "java.net.SocketException: Connection reset >>> [java.net.SocketOutputStream.socketWrite(SocketOutputStream.java:115), java.net.SocketOutputStream.write(SocketOutputStream.java:155), okio.Okio$1.write(Okio.java:78), okio.AsyncTimeout$1.write(AsyncTimeout.java:179), okio.RealBufferedSink.emitCompleteSegments(RealBufferedSink.java:171), okio.RealBufferedSink.write(RealBufferedSink.java:41), okhttp3.internal.http1.Http1Codec$FixedLengthSink.write(Http1Codec.java:286), okio.RealBufferedSink.emitCompleteSegments(RealBufferedSink.java:171), okio.RealBufferedSink.write(RealBufferedSink.java:91), okhttp3.RequestBody$2.writeTo(RequestBody.java:96), okhttp3.MultipartBody.writeOrCountBytes(MultipartBody.java:171), okhttp3.MultipartBody.writeTo(MultipartBody.java:113), okhttp3.internal.http.CallServerInterceptor.intercept(CallServerInterceptor.java:62), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:92), okhttp3.internal.connection.ConnectInterceptor.intercept(ConnectInterceptor.java:45), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:92), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:67), okhttp3.internal.cache.CacheInterceptor.intercept(CacheInterceptor.java:93), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:92), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:67), okhttp3.internal.http.BridgeInterceptor.intercept(BridgeInterceptor.java:93), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:92), okhttp3.internal.http.RetryAndFollowUpInterceptor.intercept(RetryAndFollowUpInterceptor.java:120), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:92), okhttp3.internal.http.RealInterceptorChain.proceed(RealInterceptorChain.java:67), okhttp3.RealCall.getResponseWithInterceptorChain(RealCall.java:185), okhttp3.RealCall.execute(RealCall.java:69), FunctionalTest.presignedPostPolicy_test(FunctionalTest.java:1610), FunctionalTest.runQuickTests(FunctionalTest.java:2525), FunctionalTest.main(FunctionalTest.java:2573)]"
}
```
needs to be investigated


```
{
  "name": "minio-js",
  "function": "makeBucket(bucketName, region, cb)",
  "duration": 100,
  "status": "FAIL",
  "error": "S3Error: The specified bucket is not valid. at Object.parseError (node_modules/minio/dist/main/xml-parsers.js:56:11) at node_modules/minio/dist/main/transformers.js:117:22 at DestroyableTransform._flush (node_modules/minio/dist/main/transformers.js:48:26) at DestroyableTransform.<anonymous> (node_modules/minio/node_modules/through2/node_modules/readable-stream/lib/_stream_transform.js:135:12) at finishMaybe (node_modules/minio/node_modules/through2/node_modules/readable-stream/lib/_stream_writable.js:371:12) at endWritable (node_modules/minio/node_modules/through2/node_modules/readable-stream/lib/_stream_writable.js:378:3) at DestroyableTransform.Writable.end (node_modules/minio/node_modules/through2/node_modules/readable-stream/lib/_stream_writable.js:356:5) at IncomingMessage.onend (_stream_readable.js:511:10) at endReadableNT (_stream_readable.js:974:12) at _combinedTickCallback (internal/process/next_tick.js:80:11) at process._tickCallback (internal/process/next_tick.js:104:9)"
}
```
`3bf1c743-0571-4fc7-88f8-cb64cace9f59.region` is invalid bucket on azure


```
{
  "status": "PASS",
  "message": null,
  "function": "get_bucket_policy(bucket_name, prefix)",
  "args": {
    "bucket_name": "e024f242-92da-4374-b57b-66fbc649aaa7",
    "prefix": ""
  },
  "duration": 0.47,
  "name": "minio-py",
  "description": "Tests get_bucket_policy api",
  "error": null,
  "alert": null
}
```
it says "PASS" but still it has logged here.


`mc` tests have been running still, not sure what is happening.
