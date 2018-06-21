```
mbr add ALIAS http://minio1:9000/ ACCESSKEY SECRETKEY http://minio2:9000/BUCKET/PREFIX/ ACCESSKEY SECRETKEY
mbr snapshot ALIAS tag
mbr restore ALIAS tag
mbr list ALIAS <tag>
mbr delete ALIAS <tag>
mbr delete ALIAS all --force
```