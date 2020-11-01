优先级：P0 > P1 > P2

### 存储
* [P0] 存储插件需要支持类似PVC clone的功能，目前采用改造过的[external-storage](https://github.com/lxs137/external-storage/commits/master)来实现，但这种storageclass的实现方式已经被社区所弃用，而且kubelet in-tree的ceph utils维护的不是很好。推荐切换为[ceph-csi](https://github.com/ceph/ceph-csi)，并且csi spec里就包含有CloneVolume的定义
  * 目前的[实现](https://github.com/lxs137/external-storage/commits/master)借助于`rbd cp`，并且将数据盘的元信息（e.g. 手机号）存储在rbd image的image-meta里面
  * ceph-csi对于PVC Snapshot Restore是通过`rbd snap && rbd clone`来实现的，考虑到数据盘中几乎没有什么数据量（不需要Copy On Write），为提高I/O，应当在clone之后立即flatten

### 网络
* [P2] 目前网络插件是flannel的vxlan模式，overlay网络。推荐切换为flannel的host-gw模式，提高性能

### 虚拟机
* [P0] 通过HTTP接口操纵DroidVirtVolume和DroidVirt这两个CRD，将虚拟机的管理接口API化
* [P2] wx状态的探测：通过kubevirt sidecar机制注入包含metric功能的容器；metric容器通过ssh在Android客户机内探测对应的wx状态，并将状态暴露出来，可通过liveness prober探测
* [P2] Android日志的记录：通过kubevirt sidecar机制注入包含record功能的容器；record容器记录Android客户机logcat内的日志
 

### kubevirt
* [**Done**][P0] 目前所有的虚拟机直接通过VirtualMachineInstance这个CRD描述，通过VirtualMachine更为恰当，且可以支持自动重启等功能
  * kubevirt sidecar的注入依赖于VirtualMachineInstance中的annotation，但通过VirtualMahine描述虚拟机时，这个annotation并不会被拷贝到VirtualMachineInstance的元信息中。[这个bug在这个commit才被修复](https://github.com/kubevirt/kubevirt/commit/efa9e28374fb10713fa4eba7793e77e59e794c49#diff-6170594aca64e791f8eaa31fb015292f)，意味着至少要v0.30.0之后的版本
* [**Done**][P1] 升级版本，目前版本v0.21.0