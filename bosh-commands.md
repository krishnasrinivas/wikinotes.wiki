Access will be given to the Ops manager.

bosh env vars needed: https://pcf.mammothlakes.cf-app.com/api/v0/deployed/director/credentials/bosh_commandline_credentials

`bosh deps` lists deployments
```
minio-internal-blobstore-5f2a54c99b6c043eef49   bosh-dns/1.12.0                         bosh-google-kvm-ubuntu-xenial-go_agent/456.30   -       
                                                bosh-dns-aliases/0.0.3                                                                          
                                                haproxy/9.3.0                                                                                   
                                                minio/2019-10-12T01-39-57Z                                                                      
```

```
ubuntu@mammothlakes-ops-manager:~$ bosh vms -d minio-internal-blobstore-5f2a54c99b6c043eef49 
Using environment '10.0.0.5' as user 'director'

Task 1956. Done

Deployment 'minio-internal-blobstore-5f2a54c99b6c043eef49'

Instance                                            Process State  AZ             IPs        VM CID                                   VM Type  Active  
load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854  running        us-central1-f  10.0.4.43  vm-e8eb6477-233b-4434-7d58-89347e8181fb  xlarge   true  
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254   running        us-central1-f  10.0.4.40  vm-7dfd83e7-5ef3-4701-4822-e7d10de2ccda  xlarge   true  
minio-server/841718cd-0fe5-48f0-970e-48386bc0c39a   running        us-central1-f  10.0.4.41  vm-94db8f43-accd-43a1-592f-be83e64c58cb  xlarge   true  
minio-server/941e7e09-2c80-4655-8cf8-74e9b1fa275d   running        us-central1-f  10.0.4.39  vm-7ca6bdac-9c78-48aa-6e41-488b7fb3c535  xlarge   true  
minio-server/fe5d843a-cc31-458c-82c0-e4adccebe494   running        us-central1-f  10.0.4.42  vm-f014fa1b-2a63-42aa-45b1-640c2efeb7be  xlarge   true  

5 vms

Succeeded
ubuntu@mammothlakes-ops-manager:~$ 
```

```
ubuntu@mammothlakes-ops-manager:~$ bosh ssh -d minio-internal-blobstore-5f2a54c99b6c043eef49 minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254
Using environment '10.0.0.5' as user 'director'

Using deployment 'minio-internal-blobstore-5f2a54c99b6c043eef49'

Task 1957. Done
Unauthorized use is strictly prohibited. All access and activity
is subject to logging and monitoring.
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.15.0-65-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

Last login: Sat Nov 23 00:05:10 2019 from 10.0.0.2
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:~$ 
```

```
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:~$ sudo -s
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:~# cd /var/vcap/jobs/minio-server
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/jobs/minio-server# ls bin/
ctl  health_check
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/jobs/minio-server# ls config/
ca.crt  private.key  public.crt
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/jobs/minio-server# ls
bin  config  dns  monit  packages
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/jobs/minio-server# 
```

```
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/jobs/minio-server# cd /var/vcap/sys/log/minio-server/
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/sys/log/minio-server# ls
minio-server.stderr.log  minio-server.stdout.log
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/sys/log/minio-server# tail minio-server.stdout.log 

Browser Access:
   http://10.0.4.40:9000  http://169.254.0.2:9000  http://127.0.0.1:9000

Object API (Amazon S3 compatible):
   Go:         https://docs.min.io/docs/golang-client-quickstart-guide
   Java:       https://docs.min.io/docs/java-client-quickstart-guide
   Python:     https://docs.min.io/docs/python-client-quickstart-guide
   JavaScript: https://docs.min.io/docs/javascript-client-quickstart-guide
   .NET:       https://docs.min.io/docs/dotnet-client-quickstart-guide
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/sys/log/minio-server# 
```

```
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/sys/log/minio-server# ps ax|grep minio
 8411 ?        S<l    1:04 /var/vcap/packages/minio/minio server -C /var/vcap/store/minio-config --address :9000 http://10.0.4.39/var/vcap/store/minio-server/ http://10.0.4.40/var/vcap/store/minio-server/ http://10.0.4.41/var/vcap/store/minio-server/ http://10.0.4.42/var/vcap/store/minio-server/
15760 pts/0    S+     0:00 grep --color=auto minio
minio-server/2d1fbbba-72b1-44f0-bb41-03d52f6e8254:/var/vcap/sys/log/minio-server# 
```

```
ubuntu@mammothlakes-ops-manager:~$ bosh ssh -d minio-internal-blobstore-5f2a54c99b6c043eef49 load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854
Using environment '10.0.0.5' as user 'director'

Using deployment 'minio-internal-blobstore-5f2a54c99b6c043eef49'

Task 1962. Done
Unauthorized use is strictly prohibited. All access and activity
is subject to logging and monitoring.
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.15.0-65-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

Last login: Sat Nov 23 00:07:40 2019 from 10.0.0.2
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854:~$ sudo -s
load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854:~# cd /var/vcap/jobs/haproxy/
load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854:/var/vcap/jobs/haproxy# ls
bin  config  data  helpers  monit  packages
load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854:/var/vcap/jobs/haproxy# ls bin/
haproxy_ctl  monit_debugger
load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854:/var/vcap/jobs/haproxy# ls config/
backend-ca-certs.pem  blacklist_cidrs.txt  client-ca-certs.pem         haproxy.config  ssl_redirect.map
backend-crt.pem       certs.ttar           client-revocation-list.pem  ssl             whitelist_cidrs.txt
load-balancer/45f3c326-af08-4b0a-b988-1e2366cd9854:/var/vcap/jobs/haproxy# 
```



