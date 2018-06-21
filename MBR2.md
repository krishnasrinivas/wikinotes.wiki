```
mbr add ALIAS http://ACCESSKEY:SECRETKEY@minio1:9000/ http://ACCESSKEY:SECRETKEY@minio2:9000/BUCKET/PREFIX/
mbr snapshot ALIAS tag
mbr restore ALIAS tag
mbr list ALIAS <tag>
mbr delete ALIAS <tag>
mbr delete ALIAS all --force
```
