Build an in-kernel Cubefs client, and push it to the Linux kernel


## 整体架构
**CubeFS kernel client** 是以 linux 内核驱动方式部署的分布式文件系统客户端，它的目标是为使用 CubeFS 的用户提供与使用本地文件系统相似的体验。
客户端同时支持 POSIX 文件接口和 Nvidia GPUDirect Storage (GDS) 的 cuFile 文件接口，可用于传统文件存储、容器平台和支持 GDS 的机器学习应用等场景。

![架构图](https://ocs-cn-south1.heytapcs.com/meet-android/cfs-linux-kernel-client-arch.png)

## 缓存模型
客户端使用 Linux 内核 PageCache 缓存文件数据。当触发内核的 page 回写机制时，缓存数据写入后端集群。
客户端使用 Linux 内核 InodeCache 和 DentryCache 缓存文件 inode 信息。由于不同节点的客户端同时写一个文件会导致缓存不一致问题，因此 kernel 客户端和 fuse 客户端一样，不支持并发写一个文件。

## GDS 支持
GDS 允许 RDMA 网卡直接访问 GPU 内存，有助于增加 GPU 应用读写文件的 IO 带宽，减少 IO 时延，并降低其 CPU 负载。
客户端在开启 GDS 特性后，文件将以 O_DIRECT 方式打开，客户端不会再缓存文件数据。应用层读写文件时，客户端通过 nvidia-fs.ko 将应用层的GPU内存地址转换成 DMA 地址，并将其发送到服务端，由服务端 RDMA 网卡负责对客户端的 DMA 地址读取或填充。

## 挂载方法
客户端的挂载命令用法如下：
`mount -t cubefs -o OPTIONS //MASTER/VOLUME MOUNTPOINT`

例如，用以下命令将单机部署的 CubeFS 集群的卷 ltptest 挂载到 /mnt/cubefs 目录下:

`mkdir /mnt/cubefs`

`mount -t cubefs -o owner=ltptest //172.16.1.101:17010,172.16.1.102:17010,172.16.1.103:17010/ltptest`

`/mnt/cubefs`
