# droidvirt to esxi

1. 查询 Droidvirt 虚拟机信息，获取 Android 数据盘 DATA_PVC 所对应的 PVC
``` 
$ kubectl get dv -n droidvirt
NAME                OS_PVC                          DATA_PVC                                      VMI_IP         GATEWAY_VNC_URL                                  PHASE          AGE
phone-16712522733   android-os-wx673-202003181734   phone-16712522733-migration-propagation-pvc   10.244.2.72    /droid/266973d3-56d9-492b-98d6-115af3a649c4/ws   ServiceReady   343d
```

2. 删除 Droidvirt 虚拟机
```
$ kubectl get dv phone-16712522733 -n droidvirt -o yaml > phone-16712522733.dv.yaml
$ kubectl delete dv phone-16712522733 -n droidvirt
```

3. 查询 PVC 所指的 PV 信息，并从 PV 中获取到在 ceph 中的 image 与 pool 的名称
```
$ kubectl get pvc phone-16712522733-migration-propagation-pvc -n droidvirt -o json | jq .spec.volumeName
"pvc-391caa1e-23b7-4eb2-ac7b-d9e5ca640d89"
$ kubectl get pv pvc-391caa1e-23b7-4eb2-ac7b-d9e5ca640d89 -o json | jq .spec.rbd
{
  "fsType": "ext4",
=>"image": "kubernetes-dynamic-pvc-d80c2788-192b-11eb-8194-0e0f6ab385b5",
  "keyring": "/etc/ceph/keyring",
  "monitors": [
    "192.168.10.101:6789",
    "192.168.10.102:6789",
    "192.168.10.103:6789"
  ],
=>"pool": "droid",
  "secretRef": {
    "name": "ceph-secret",
    "namespace": "external-storage"
  },
  "user": "kube"
}
```

4. 将 ceph rbd image 映射到宿主机的 /dev/rbd* 设备上
```
$ sudo rbd map droid/kubernetes-dynamic-pvc-d80c2788-192b-11eb-8194-0e0f6ab385b5
/dev/rbd3
$ sudo fdisk -l /dev/rbd3
...
Device      Boot Start      End  Sectors Size Id Type
/dev/rbd3p1       8192 16777215 16769024   8G 83 Linux
$ sudo mkdir -p /mnt/phone-16712522733 & sudo mount /dev/rbd3p1 /mnt/phone-16712522733
$ sudo ls -l /mnt/phone-16712522733
total 28
drwxr-xr-x 3 root    root     4096 Oct 28  2020 app
drwx------ 2 root    root    16384 Nov  3  2019 lost+found
drwxrwx--- 4    1023    1023  4096 Nov  2  2019 media
drwx--x--x 2 wegroup wegroup  4096 Nov  2  2019 user
```


# esxi to droidvirt