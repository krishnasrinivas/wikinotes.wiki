This comes with the restriction that parts have to be aligned to 1MB except the last part.

Client sets `X-Amz-Calculate-Super-SHA256: true` in initiate-multipart-upload indicating that client is going to send 1MB aligned parts and that server should calculate `X-Amz-Super-SHA256`

During complete multipart the server returns `X-Amz-Super-SHA256: HASH`

where `HASH = sha256(shasPart1..., shasPart2..., shasPart3...)`

`shasPart1 = [HASH1, HASH2, HASH3, ...]`

`shasPart2 = [HASH1, HASH2, HASH3, ...]`

`shasPart3 = [HASH1, HASH2, HASH3, ...]`

where HASH1, HASH2 etc are hashes of 1MB blocks.

In case of simple PutObject(), `HASH = sha256(HASH1, HASH2, HASH3 ...)`

