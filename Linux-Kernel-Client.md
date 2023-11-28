Build an in-kernel Cubefs client, and push it to the Linux kernel


## 整体架构
**CubeFS kernel client** 是以 linux 内核驱动方式部署的分布式文件系统客户端，它的目标是为使用 CubeFS 的用户提供与使用本地文件系统相似的体验。
客户端同时支持 POSIX 文件接口和 Nvidia GPUDirect Storage (GDS) 的 cuFile 文件接口，可用于传统文件存储、容器平台和支持 GDS 的机器学习应用等场景。

![架构图](https://ocs-cn-south1.heytapcs.com/meet-android/cfs-linux-kernel-client-arch.png)

## 缓存模型
客户端使用Linux内核PageCache缓存文件数据。当触发内核的page回写机制时，缓存数据写入后端集群。客户端使用Linux内核InodeCache和DentryCache缓存文件inode信息。由于不同节点的客户端同时写一个文件会导致缓存不一致问题，因此kernel客户端和fuse客户端一样，不支持并发写一个文件。
客户端支持启动时配置缓存过期时间，可配置过期时间的缓存类型如下：
* dentry有效性
* inode属性信息
* inode配额信息

## GDS 支持
GDS 允许 RDMA 网卡直接访问 GPU 内存，有助于增加 GPU 应用读写文件的 IO 带宽，减少 IO 时延，并降低其 CPU 负载。
客户端在开启 GDS 特性后，文件将以 O_DIRECT 方式打开，客户端不会再缓存文件数据。应用层读写文件时，客户端通过 nvidia-fs.ko 将应用层的GPU内存地址转换成 DMA 地址，并将其发送到服务端，由服务端 RDMA 网卡负责对客户端的 DMA 地址读取或填充。

## GDS 文件读写
客户端开启 GDS 特性后，应用需要调用 CUDA 库读写文件，文件读写流程如下图。在使用 GDS 读写文件时，需要将使用 POSIX 接口打开的文件描述符注册到 CUDA 驱动，其他流程基本类似。


## 安装依赖
客户端的安装依赖分为未开启 GDS 和开启 GDS 两种情况：
未开启 GDS 特性的客户端只依赖 Linux 内核的虚拟文件系统(VFS)，客户端需要安装并运行在版本 3.10.0 或者更高版本的 Linux 内核中
开启 GDS 特性的客户端依赖的组件包括：VFS、GDS 用户级库 libcufile.so、GDS内核级库 nvidia-fs.ko。建议客户端运行的 Linux 发行版本为 ubuntu 20.04、ubuntu 22.04

## 挂载方法
客户端的挂载命令用法如下：
`mount -t cubefs -o OPTIONS //MASTER/VOLUME MOUNTPOINT`

其中OPTIONS的详细参数如下:
owner：卷的拥有者
dentry_cache_valid_ms：dentry缓存有效期，默认5s
attr_cache_valid_ms：inode属性缓存有效期，默认30s
quota_cache_valid_ms：inode配额缓存有效期，默认120s
enable_quota：是否启用配额管理，默认为false
例如，用以下命令将单机部署的CubeFS集群的卷ltptest挂载到/mnt/cubefs目录下

例如，用以下命令将单机部署的 CubeFS 集群的卷 ltptest 挂载到 /mnt/cubefs 目录下:

`mkdir /mnt/cubefs`
`mount -t cubefs -o owner=ltptest,enable_quota=true \`
`//172.16.1.101:17010,172.16.1.102:17010,172.16.1.103:17010/ltptest \`
`/mnt/cubefs`
