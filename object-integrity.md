approach-1:
----------

This comes with the restriction that parts have to be aligned to 1MB except the last part.

Client sets `X-Amz-Calculate-Super-SHA256: true` in initiate-multipart-upload.

During complete multipart the server returns `X-Amz-Calculate-SHA256: HASH`

where `HASH = sha256(shasPart1..., shasPart2..., shasPart3...)`

`shasPart1 = [HASH1, HASH2, HASH3, ...]`

`shasPart2 = [HASH1, HASH2, HASH3, ...]`

`shasPart3 = [HASH1, HASH2, HASH3, ...]`

In case of simple PutObject(), `HASH = sha256(HASH1, HASH2, HASH3 ...)`

