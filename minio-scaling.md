Minio took this approach to build for very large scale. design philosophy is to build many small manageable units rather than one giant monolithic distributed unit. This way, you may even run many minio instances of different versions cohosted on the same hardware infrastructure. Failure is self contained within each unit. take a look at this use case: https://blog.minio.io/scalable-genomics-data-processing-pipeline-with-alluxio-mesos-and-minio-a8360e54b11a

However we are planning to relax the 16 drive limit per tenant to 288 drives per tenant. @frank is working on it. But we recommend the use the large drive count model for legacy deployments

Cloud native applications should not require large distributed single name space storage cassandra, gluster, ceph are all older approaches.