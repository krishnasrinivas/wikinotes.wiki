approach-1:
----------

This comes with the restriction that parts have to be aligned to 1MB except the last part.

Client sets `X-Amz-Calculate-Super-SHA256: true` in initiate-multipart-upload.

During complete multipart the server returns `X-Amz-Super-SHA256: HASH`

where `HASH = sha256(shasPart1..., shasPart2..., shasPart3...)`

`shasPart1 = [HASH1, HASH2, HASH3, ...]`

`shasPart2 = [HASH1, HASH2, HASH3, ...]`

`shasPart3 = [HASH1, HASH2, HASH3, ...]`

where HASH1, HASH2 etc are hashes of 1MB blocks.

In case of simple PutObject(), `HASH = sha256(HASH1, HASH2, HASH3 ...)`

approach-2
----------
The client advertises part-size in initiate-multipart-upload: `X-Amz-Calculate-Super-SHA256: 5242880`
Now all the parts except the last part will be of the size 5MB

On complete-multipart, the server responds with `X-Amz-Super-SHA256: 5242880-HASH`
where HASH = sha256(shaPart1, shaPart2, shaPart3...)

The logic can be adapter to simple PutObject(), i.e `X-Amz-Calculate-Super-SHA256: LENGTH` where LENGTH is same as content-length of the putObject() request

This approach is not desirable because of we copy the object to a different S3 endpoint/bucket with a different part size, the X-Amz-Super-SHA256 will change


