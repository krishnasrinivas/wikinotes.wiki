```
{
  "version": "2.0.0",
  "format": "xl",
  "objects": [
    {
      "id": "d6b40254-d942-4bcc-9fa2-60756ecfc006",
      "type": "source",
      "source": {
        "stat": {
          "size": 1024,
          "modTime": "2020-01-07T16:02:59.736363457-08:00"
        },
        "erasure": {
          "algorithm": "klauspost/reedsolomon/vandermonde",
          "data": 8,
          "parity": 8,
          "blockSize": 10485760,
          "index": 1,
          "distribution": [
            1,
            2,
            3,
            4,
            5,
            6,
            7,
            8,
            9,
            10,
            11,
            12,
            13,
            14,
            15,
	    16
          ],
          "checksum": {
            "algorithm": "highwayhash256S",
          }
        },
        "minio": {
          "release": "DEVELOPMENT.GOGET"
        },
        "meta": {
          "content-type": "application/octet-stream",
          "etag": "ae596e96d15cfed1d137c2e99de50754"
        },
        "parts": [
          {
            "number": 1,
            "name": "part.1",
            "etag": "",
            "size": 1024,
          },
          {
            "number": 2,
            "name": "part.2",
            "etag": "",
            "size": 1024,
          }
        ]
      }
    },
    {
      "id": "b30c6f9d-6258-44ca-8661-8c8f92399c7d",
      "type": "copy",
      "copy": {
        "sourceId": "d6b40254-d942-4bcc-9fa2-60756ecfc006",
        "stat": {
          "size": 1024,
          "modTime": "2020-01-07T16:02:59.736363457-08:00"
        },
        "erasure": {
          "algorithm": "klauspost/reedsolomon/vandermonde",
          "data": 8,
          "parity": 8,
          "blockSize": 10485760,
          "index": 1,
          "distribution": [
            1,
            2,
            3,
            4,
            5,
            6,
            7,
            8,
            9,
            10,
            11,
            12,
            13,
            14,
            15,
	    16
          ],
          "checksum": {
            "algorithm": "highwayhash256S",
          }
        },
        "minio": {
          "release": "DEVELOPMENT.GOGET"
        },
        "meta": {
          "content-type": "application/octet-stream",
          "etag": "dc7cbd0700092050951b9063b94eb68a"
        },
        "parts": [
          {
            "number": 1,
            "name": "part.1",
            "etag": "",
            "size": 1024,
          },
          {
            "number": 2,
            "name": "part.2",
            "etag": "",
            "size": 1024,
          }
        ]
      }
    },
    {
      "id": "4d5860c6-cfa3-4a00-ab36-7c14b0db6349",
      "type": "delete",
      "delete": {
        "stat": {
          "modTime": "2020-01-07T16:02:59.736363823-08:00",
        }
      }
    }
  ]
}
```

The `[]objects` contains all the different versions of the object. This array can have 3 kinds of objects:
1) `source`: If the object is uploaded the usual way: putobject, multipart-put, copyobject
2) `copy`: If the object was copied(restored) from the older version to the latest using the copyobject API. This an optimization so that when an older version object is restored we don't copy the data, but just create metadata in the xl.json
3) `delete`: This is the delete-marker

The last element of this array is the latest. In the above ex. delete-marker is the latest element.

We will support versioning on newly created buckets. i.e we don't support versioning on xl.json `1.0.X`

backend directory tree structure:
```
disk1/
└── bucket
    └── object
        ├── a192c1d5-9bd5-41fd-9a90-ab10e165398d
        │   └── part.1
        ├── c06e0436-f813-447e-ae5e-f2564df9dfd4
        │   └── part.1
        ├── df433928-2dcf-47b1-a786-43efa0f6b424
        │   └── part.1
        └── xl.json
```

