1、clone cubefs-csi代码

```plain
git clone https://github.com/cubefs/cubefs-csi.git
```
2、进入cubefs-csi目录
```plain
cd cubefs-csi
```
3、构建镜像
```plain
go clean -cache
go clean -testcache
go clean -modcache
sudo make image IMAGE_TAG=3.5.2
```
制作csi镜像需要go1.18以上版本。

4、执行docker images可以查看刚才构建的镜像

5、重命名镜像的标签

```plain
docker tag cubefs/cfs-csi-driver:3.0.0 cubefs/cfs-csi-driver:v3.5.0
```