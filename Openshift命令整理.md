# 查询版本信息
```bash
[root@ose0 ~]# openshift version
openshift v3.9.0+ba7faec-1
kubernetes v1.9.1+a0ce1bc657
etcd 3.2.16

```

# 查看系统events

```bash
[root@ose0 ~]# oc get event
LAST SEEN   FIRST SEEN   COUNT     NAME                                       KIND                    SUBOBJECT   TYPE   
   REASON                 SOURCE                               MESSAGE57s         3d           14623     ansible-service-broker.15449b6bd70f8cd1    ClusterServiceBroker                Warning
   ErrorFetchingCatalog   service-catalog-controller-manager   Error getting broker catalog: Get https://asb.openshift-ansible-service-broker.svc:1338/ansible-service-broker/v2/catalog: dial tcp 172.30.202.5:1338: getsockopt: no route to host11m         3d           246       template-service-broker.15449bb3c7d140cf   ClusterServiceBroker                Normal 
   FetchedCatalog         service-catalog-controller-manager   Successfully fetched catalog entries from broker.8m          2h           558       test-nfs.154582ec8b5fdb56                  PersistentVolumeClaim               Normal 
   FailedBinding          persistentvolume-controller          no persistent volumes available for this claim and no storage class is set
```
# 打印当前session的token
```bash
[root@ose0 ~]# oc whoami -t 
rpRDWgXj0n1HHj7bNPjvavh_WzoDbU1v0_ETWt1y620
[root@ose0 ~]# 
[root@ose0 ~]# oc help whoami
Show information about the current session 

The default options for this command will return the currently authenticated user name or an empty string.  Other flags
support returning the currently used token or the user context.

Usage:
  oc whoami [options]

Options:
  -c, --show-context=false: Print the current user context name
      --show-server=false: If true, print the current server's REST API URL
  -t, --show-token=false: Print the token the current session is using. This will return an error if you are using a
different form of authentication.

Use "oc options" for a list of global command-line options (applies to all commands).
```
