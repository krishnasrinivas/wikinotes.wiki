Let's assume minio-1 to minio-4 servers have an internal IP for internode traffic and an external IP for client traffic.
On minio-1 to minio-4 configure /etc/hosts such that minio-1 minio-2 minio-3 minio-4 resolve to internal IP address:
```
minio-1:
tcpthroughput server --port 8001
tcpthroughput muxserver --port 8000 --servers minio-2:8001,minio-3:8001,minio-4:8001
tcpthroughput client --server localhost:8000

minio-2:
tcpthroughput server --port 8001
tcpthroughput muxserver --port 8000 --servers minio-1:8001,minio-3:8001,minio-4:8001
tcpthroughput client --server localhost:8000

minio-3:
tcpthroughput server --port 8001
tcpthroughput muxserver --port 8000 --servers minio-1:8001,minio-2:8001,minio-4:8001
tcpthroughput client --server localhost:8000

minio-4:
tcpthroughput server --port 8001
tcpthroughput muxserver --port 8000 --servers minio-1:8001,minio-2:8001,minio-3:8001
tcpthroughput client --server localhost:8000
```
Now you can observce rx/tx throughput on internal and external interfaces using vnstat -i <interface>
and see that rx/tx throughput is much less than 40Gbps

On client-1 configure /etc/hosts such that "minio" resolves to external IP of minio-1
On client-2 configure /etc/hosts such that "minio" resolves to external IP of minio-2
On client-3 configure /etc/hosts such that "minio" resolves to external IP of minio-3
On client-4 configure /etc/hosts such that "minio" resolves to external IP of minio-4

On all the client-1 to client-4 machines run:
```
tcpthroughput client --server minio:8001
```
Now you can observce rx/tx throughput on internal and external interfaces using vnstat -i <interface>
and see that rx/tx throughput further falls down.
