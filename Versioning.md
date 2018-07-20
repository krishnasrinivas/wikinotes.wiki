versionID is of the time stamp format `2018-07-19T23-54-03.470361222Z`

Sample flow and backend structure:
bucket-name is "documents" object-name is "hello.txt"
1) Object versioning not enabled. User does a PutObject

backend on disk1:
```
krishna@escape:~$ tree export-xl/disk1/documents/
export-xl/disk1/documents/
└── hello.txt
    ├── part.1
    └── xl.json

1 directory, 2 files
krishna@escape:~$ 
```

2) User enables versioning on the bucket
```
krishna@escape:~$ emacs export-xl/disk1/.minio.sys/buckets/documents/versioning.json/
part.1   xl.json  
krishna@escape:~$
```

Contents of the versioning.json file:
```
<VersioningConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/"> 
  <Status>Enabled</Status> 
</VersioningConfiguration>
```

3) User does PutObject of hello.txt

backend on disk1:
```
krishna@escape:~/export-xl/disk1/documents$ tree .
.
├── hello.txt
│   ├── part.1
│   └── xl.json
└── hello.txt.versions
    └── 0
        ├── part.1
        └── xl.json

3 directories, 4 files
krishna@escape:~/export-xl/disk1/documents$ 
```

The `hello.txt/` got renamed to `hello.txt.versions/0`

The newly uploaded hello.txt's xl.json will contain `VersionID: 2018-07-20T01-41-19.342Z`

4) User does PutObject of hello.txt again:

backend on disk1:
```
krishna@escape:~/export-xl/disk1/documents$ tree .
.
├── hello.txt
│   ├── part.1
│   └── xl.json
└── hello.txt.versions
    ├── 0
    │   ├── part.1
    │   └── xl.json
    └── 2018-07-20T01-41-19.342Z
        ├── part.1
        └── xl.json

4 directories, 6 files
krishna@escape:~/export-xl/disk1/documents$ 
```

The `hello.txt/` got renamed to `hello.txt.versions/2018-07-20T01-41-19.342Z`
`2018-07-20T01-41-19.342Z` is the versionId

5) User does a get on `hello.txt?versionId=2018-07-20T01-41-19.342Z`

we can translate it to `hello.txt.versions/2018-07-20T01-41-19.342Z`

6) User does a get on `hello.txt?versionId=null`

we can translate it to `hello.txt.versions/0`

7) User does a delete on `hello.txt?versionId=2018-07-20T01-41-19.342Z`

we can delete `hello.txt.versions/2018-07-20T01-41-19.342Z`

Note: there will be no support for DeleteMarkers