minio took this approach to build for very large scale. design philosophy is to build many small manageable units rather than one giant monolithic distributed unit.

this way, you may even run many minio instances of different versions cohosted on the same hardware infrastructure

failure is self contained within each unit

building one giant distributed model has numerous limitations.. that is what i learned while building gluster and supercomputers..

take a look at this use case: https://blog.minio.io/scalable-genomics-data-processing-pipeline-with-alluxio-mesos-and-minio-a8360e54b11a

we are planning to relax the 16 drive limit per tenant to 288 drives per tenant. @frank is working on it.  I would only use the large drive count model for legacy deployments

cloud native applications should not require large distributed single name space storage
cassandra, gluster, ceph are all older approaches.