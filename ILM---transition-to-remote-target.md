```
mc admin ilm [add|rm|ls|set|export|import] TARGE/BUCKET BACKEND ARGS
ARN = 'arn:minio:ilm:us-east-1:c5be6b16-769d-432a-9ef1-4567081f3566:'
```

BACKEND can be:

s3

glacier

azure

gcs

```
mc ilm [import|export] TARGET/BUCKET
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
                    "Target": "ARN1"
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
                    "Target": "ARN2"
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
                    "Target": "ARN3"
                }
            ]
        },
    ]
}

```
