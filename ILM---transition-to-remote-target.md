```
bash$ mc admin ilm TARGET/BUCKET BACKEND ARGS
ARN = 'arn:minio:ilm::c5be6b16-769d-432a-9ef1-4567081f3566:'
```

```
mc admin bucket remote add sitea/sourcebucket https://foobar:foo12345@minio.siteb.example.com/targetbucket/prefix --service "transition" --region "us-west-1" --label "customglacier" --target-type glacier --storage-class IA
ARN = 'arn:minio:ilm::c5be6b16-769d-432a-9ef1-4567081f3566:'


mc admin bucket remote rm myminio/srcbucket --arn "arn:minio:replication:us-west-1:993bc6b6-accd-45e3-884f-5f3e652aed2a:dest1"
```

BACKEND can be:

s3

glacier

azure

gcs

```
mc ilm [add|rm|ls|set|export|import] TARGET/BUCKET
```
config file:
```
{
    "Rules": [
        {
            "ID": "Move rotated logs to Glacier",
            "Prefix": "prefix1/",
            "Status": "Enabled",
            "Transitions": [
                {
                    "Date": "2015-11-10T00:00:00.000Z",
                    "Target": "customglacier"
                }
            ]
        },
        {
            "ID": "Move rotated logs to Glacier",
            "Prefix": "prefix2/",
            "Status": "Enabled",
            "Transitions": [
                {
                    "Date": "2015-11-10T00:00:00.000Z",
                    "Target": "LABEL2/CLASS"
                }
            ]
        },
        {
            "ID": "Move rotated logs to Glacier",
            "Prefix": "prefix3/",
            "Status": "Enabled",
            "Transitions": [
                {
                    "Date": "2015-11-10T00:00:00.000Z",
                    "Target": "LABEL3/CLASS"
                }
            ]
        },
    ]
}

```
