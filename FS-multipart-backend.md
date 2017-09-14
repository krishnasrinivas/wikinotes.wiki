Lock free FS multipart backend is possible which also supports ListMultipartUploads (with restrictions) and ListParts

in `.minio.sys/multipart` we can have:

`sha256(bucket/object)`/`uploadID`/[`fs.json`, `1.etag`, `2.etag` ....]

This way we can serve `ListMultipartUploads` without support for recursive listing. i.e we can return uploadIDs only for the requested bucket and object.

`fs.json` will no longer contain parts related info, i.e it will not contain:
```
  "parts": [
    {
      "number": 1,
      "name": "object1",
      "etag": "41d64a9e299e67b5e373901c9d52df8f",
      "size": 2461
    }
```

Instead partNumber and etag will be available in the file name of the part i.e like `1.d41d8cd98f00b204e9800998ecf8427e`. `fs.json` will contain user metadata.

ListParts will list and return only one entry per part, if there were multiple parts uploaded for the same part then latest part is returned depending on mtime.





