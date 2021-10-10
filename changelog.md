## Upgrade from v0.21.0 -> v0.34.0
* 对MacOS虚拟机的支持：需要QEMU在编译时包含vmxnet3和isa-applesmc这两种设备。kubevirt-v0.34.0自带的virt-launcher中的QEMU没有支持这两种设备，重新编译virt-launcher镜像，并在virt-controller的启动参数中指定virt-launcher镜像版本
* 编译virt-launcher镜像：该镜像依赖于[libvirt镜像](https://github.com/droidvirt/libvirt/tree/qemu-5.1.0)，在构建时将自带版本virt-launcher中的编译产物直接添加到新生成的libvirt镜像中即可
```Dockerfile
FROM kubevirt/virt-launcher@sha256:9ac34444fa8aa08a70a3ccc2009766473bdd5ae706f75dddb36513d63f2eacb2 AS binary-base

FROM registry.cn-shanghai.aliyuncs.com/droidvirt/libvirt:qemu-5.1.0-5
WORKDIR /usr/bin
COPY --from=binary-base /.version /.version
COPY --from=binary-base /usr/bin/virt-launcher /usr/bin/virt-launcher
COPY --from=binary-base /usr/bin/container-disk /usr/bin/container-disk
ENTRYPOINT ["/usr/bin/virt-launcher"]
```
* MacOS虚拟机自动启动：Mojave版本的OSX使用clover作为bootloader，可在配置文件中指定默认启动的磁盘名称，这个磁盘名称在第一次安装OSX的时候可以为它命名（注意，这个磁盘名称和QEMU中设定的disk alias没有关系）具体的clover配置文件见`rbd info sdktest/osx-clover-autoboot`

## IMPORTANT
* 对于没有启用selinux的宿主机，需要包含这个[commit](https://github.com/kubevirt/kubevirt/pull/4232)，否则virt-handler与virt-launcher之间由于selinux权限的隔离，virt-handler无法chroot到virt-launcher的rootfs下，进行网卡配置等操作。