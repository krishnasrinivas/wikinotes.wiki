```
{
  "version": "2.0.0",
  "format": "xl",
  "xl": {
    "journal": [
      {
	"type": "object",
	"object": {
	  "id":     "00000000-0000-0000-0000-000000000000",
	  "data": {
	    "dir": "9dd7d884-121a-41e9-9a4e-d64e608d1b51",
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
		"algorithm": "highwayhash256S"
              }
            },
            "parts": [
              {
		"number": 1,
		"name": "part.1",
		"size": 1024,
		"meta": {
		  "etag": ""
		}
              },
              {
		"number": 2,
		"name": "part.2",
		"size": 1024,
		"meta": {
		  "etag": ""
		}
              }
            ]
	  },
          "stat": {
            "size": 1024,
            "modTime": "2020-01-07T16:02:59.736363457-08:00"
          },
          "meta": {
	    "sys": {
	      "minio-release": "DEVELOPMENT.GOGET",
              "etag": "dc7cbd0700092050951b9063b94eb68a"
	    },
	    "user" : {
              "content-type": "application/octet-stream"
	    }
	  }
	}
      },
      {
	"type": "object",
	"object": {
	  "id": "d6b40254-d942-4bcc-9fa2-60756ecfc006",
	  "data": {
	    "dir": "b6e7817e-218f-4649-a08b-ab92129faf48",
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
		"algorithm": "highwayhash256S"
              }
            },
            "parts": [
              {
		"number": 1,
		"name": "part.1",
		"size": 1024,
		"meta": {
		  "etag": ""
		}
              },
              {
		"number": 2,
		"name": "part.2",
		"size": 1024,
		"meta": {
		  "etag": ""
		}
              }
            ]
	  },
          "stat": {
            "size": 1024,
            "modTime": "2020-01-07T16:02:59.736363457-08:00"
          },
          "meta": {
	    "sys": {
	      "minio-release": "DEVELOPMENT.GOGET",
              "etag": "dc7cbd0700092050951b9063b94eb68a"
	    },
	    "user" : {
              "content-type": "application/octet-stream"
	    }
          }
	}
      },
      {
	"type": "link",
	"link": {
	  "id": "b30c6f9d-6258-44ca-8661-8c8f92399c7d",
	  "data": {
	    "dir":"9dd7d884-121a-41e9-9a4e-d64e608d1b51",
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
		"algorithm": "highwayhash256S"
              }
            },
	    "parts": [
              {
		"number": 1,
		"name": "part.1",
		"size": 1024,
		"meta": {
		  "etag": ""
		}
              },
              {
		"number": 2,
		"name": "part.2",
		"size": 1024,
		"meta": {
		  "etag": ""
		}
              }
            ]
	  },
          "stat": {
            "size": 1024,
            "modTime": "2020-01-07T16:02:59.736363457-08:00"
          },
          "meta": {
	    "sys": {
	      "minio-release": "DEVELOPMENT.GOGET",
              "etag": "dc7cbd0700092050951b9063b94eb68a"
	    },
	    "user" : {
              "content-type": "application/octet-stream"
	    }
          }
	}
      },
      {
	"type": "delete",
	"delete": {
	  "id": "4d5860c6-cfa3-4a00-ab36-7c14b0db6349",
          "stat": {
            "modTime": "2020-01-07T16:02:59.736363823-08:00"
          }
	}
      }
    ]
  }
}
```

The `[]journal` contains all the different versions of the object. This array can have 3 kinds of objects:
1) `object`: If the object is uploaded the usual way: putobject, multipart-put, copyobject
2) `link`: If the object was copied(restored) from the older version to the latest using the copyobject API. This an optimization so that when an older version object is restored we don't copy the data, but just create metadata in the xl.json `link` and `object` will share the same backend data directory.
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


Data structures:
```
type xlMetaV2DeleteMarker struct {
	VersionID string    `json:"id"`
	ModTime   time.Time `json:"modTime"`
}

type xlMetaV2Object struct {
	VersionID string `json:"id"`
	Data      struct {
		Dir     string `json:"dir"`
		Erasure struct {
			Algorithm    string `json:"algorithm"`
			Data         int    `json:"data"`
			Parity       int    `json:"parity"`
			BlockSize    int    `json:"blockSize"`
			Index        int    `json:"index"`
			Distribution []int  `json:"distribution"`
			CheckSum     struct {
				Algorithm string `json:"algorithm"`
			} `json:"checksum"`
		} `json:"erasure"`
		Parts []struct {
			Number int               `json:"number"`
			Name   string            `json:"name"`
			Size   int               `json:size`
			Meta   map[string]string `json:"meta"`
		} `json:"parts"`
	}
	Stat struct {
		Size    int       `json:"size"`
		ModTime time.Time `json:"modTime"`
	} `json:"stat"`
	Meta struct {
		Sys  map[string]string `json:"sys"`
		User map[string]string `json:"user"`
	} `json:"meta"`
}

type xlMetaV2Link xlMetaV2Object

type xlMetaV2JournalEntry struct {
	Type         string                `json:"type"`
	DeleteMarker *xlMetaV2DeleteMarker `json:"delete,omitempty"`
	Object       *xlMetaV2Object       `json:"object,omitempty"`
	Link         *xlMetaV2Link         `json:"link,omitempty"`
}

type xlMetaV2 struct {
	Version string `json:"version"` // Version of the current `xl.json`.
	Format  string `json:"format"`  // Format of the current `xl.json`.
	XL      struct {
		Journal []xlMetaV2JournalEntry `json:"journal"`
	} `json:"xl"`
}
```