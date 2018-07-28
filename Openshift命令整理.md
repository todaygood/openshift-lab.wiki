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