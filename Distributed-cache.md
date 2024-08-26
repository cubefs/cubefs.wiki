# CFS分布式缓存方案

## 整体设计

![架构示意图](https://github.com/cubefs/cubefs/blob/flash_cache/docs/source/pic/flash_cache_arch.png)

架构图展示了几个模块之间在缓存方案设计的关键链路上的关系。其中红色标识的模块为方案涉及需要进行调整改造的模块。

本方案增加了一个新的模块FlashNode，并提出了一个用于组织FlashNode的虚拟组概念FlashGroup。

### FlashNode缓存服务模块

以下简称**FN**，分布式缓存架构中负责提供数据加速的模块。SDK模块在访问加速数据时与FN通信。FN负责维护缓存数据的生命周期以及缓存未命中时与DataNode进行的回源。FN将固定大小的内存通过tmpfs的方式以文件的方式缓存数据块。

|              | tmpfs | ramfs |
|--------------|-------|-------|
| 固定Capacity | 是    | 否    |
| 会使用SWAP   | 是    | 否    |

视寻址方式不同采用和寻址方案一致的方式组织索引，目前为以业务文件(inode)数据寻址。

### 索引组织方案：以业务文件(inode)数据寻址。

数据块以Volume、Inode、FileOffset为缓存数据块的Key组织索引。并保证每个数据开对应的FileOffset是按CACHE_BLOCK_SIZE对齐的FIleOffset，即可被CACHE_BLOCK_SIZE所整除。

$FileOffset^{fixed} = ⌊FileOffset ÷ CACHE\_BLOCK\_SIZE⌋ × {CACHE\_BLOCK\_SIZE}$


这种寻址方式下，由于一个缓存数据块中的数据可能涉及集群中的多个Extent，且对应的文件数据段可能发生过覆盖写，还需要维护构成该数据块的ExtentKey信息以进行校验。FlashNode启动时向Master进行注册，Master周期性和FlashNode保持通信以确定FlashNode状态。

### FlashGroup 缓存服务节点组

以下简称**FG**，是多个FlashNode(FN)组成的节点组，让同一块数据可以有多个FN节点提供加速，提高数据缓存的并发处理能力和高可用能力。

FG与FN为一对多关系，一个**FG**中包含多个**FN**, 一个FN至归属于一个FG。

$FG_1 \supset \{ FN_1 , FN_2 , FN_3 , FN_4 \}, FG_2 \supset \{FN_5 , FN_6 , FN_7 , FN_8 \}$

Master负责维护FG和FN的关系，并确保每一个FG在哈希环中的位置唯一。

**涉及模块**: Master, SDK

## 数据寻址

![数据寻址](https://github.com/cubefs/cubefs/blob/flash_cache/docs/source/pic/data-addressing.png)

数据采用基于一致性哈希的数据分布和寻址方式。将FG插入到哈希环中，FG在哈希环中的位置以FlashGroupID作为参数通过计算获得。数据寻址时根据寻址方案的不同对数据段进行寻址。

**涉及模块**: Master, SDK

### FlashGroup地址

通过计算完成FG ID到哈希环中位置Index的转换，从而确定FlashGroup在哈希环中的位置并插入到哈希环。

$Slot^{group} = Hash(FlashGroupID) \quad mod \quad 2^{32}$


- 使用数字作为FG ID时:

```go
func ComputeFGSlot (id uint64) int {
    var b = make([]byte, 8)
    binary.BigEndian.PutUint64(b, id)
    return int(crc32.ChecksumIEEE(b)) % (1 << 32) // 1<<32
}
```

- 使用字符串作为FG ID时：

```go
func ComputeFGSlot(id string) int {
    return int(crc32.ChecksumIEEE([]byte(id))) % (1 << 32) // 1<<32
}
```

Master负责维护FlashGroup并确保每一个FlashGroup在哈希环中的位置是唯一的。当新FlashGroup创建时，Master会为其分配一个ID，并通过计算检查该ID是否会在哈希环中和其他已存在FlashGroup冲突。若冲突则重新分一个新的ID。保证每个FlashGrouop在哈希环中的位置是唯一的。

**涉及模块**: Master, SDK


### 数据Key方案: 以业务文件(inode)数据范围寻址

1. 读请求对齐拆分: SDK将读请求按照请求的FileOffset和Size进行与CACHE_BLOCK_SIZE的对齐并按CACHE_BLOCK_SIZE的大小进行拆分。

2. $FileOffset^{fixed} = ⌊FileOffet^{original} ÷ CACHE\_BLOCK\_SIZE⌋ × CACHE\_BLOCK\_SIZE$

示例，以从文件偏移量20字节的位置读取5120个字节,CACHE_BLOCK_SIZE为4096为例：

$FileOffset^{original} = 20, Size = 5120, CACHE\_BLOCK\_SIZE = 4096\rightarrow
\left\{
\begin{array}{rcl}
LookupKey_1:\quad FileOffset^{fixed} = 0, ReadOffset = 20, ReadSize = 4076 \\
LookupKey_2: FileOffset^{fixed} = 4096, ReadOffset = 0, ReadSize = 1044
\end{array}
\right.$

3. 接下来对拆分出来的数据块的Key做寻址。即对$Volume、Inode、FileOffset^{fixed}$进行Hash计算后与$2^{32}$取模得到该数据块在哈希环中的Slot位置。

4. $Slot^{block} = Hash(Volume, Inode, FileOffset^{fiexed}) \quad mod \quad 2^{32}$


### 通过数据Key确定数据所在的FlashGroup

根据计算出的数据所在Slot位确定哈希环中从该位开始(包括该位置)顺时针查找到的第一个FG。哈希环可以简单抽象为一个一维有序数组，元素为FG，按FG的SlotID正序排序。使用二分查找找到数组中第一个大于等于数据SlotID的FG。

### 业务文件数据范围寻址

该寻址方案下每个缓存数据块可能包含急群众多个Extent的中的部分数据。回源需要的必要信息包括数据块涉及的所有ExtentKey信息以及这些ExtentKey对应的Data Partition复制组的Host信息。


## 数据缓存读

客户端中维护了集群中所有的FlashGruop及FlashNode信息，并周期性从Master更新
完整的FlashGroup及FlashNode信息，在内存中组织哈希环数据架构。数据寻址由SDK
在请求前进行计算。寻址发生在确定数据ExtentKey信息后。

1. 读端SDK根据Volume配置信息及缓存路径信息确定该文件是否需要进入缓存读链路。
如果需要读加速，则从FlashNode读取数据，否则直接DataNode读取数据。

2. SDK确定要读取数据的ExtentKey信息后，对读请求进行对其拆分并完成寻址，寻址
过程详见《数据与数据寻址章节》。

3. 根据Volume的高可用类型选择对应的就近读策略(NearRead、ICMP分级)选择

    > OpCacheRead请求的Arg字段编码携带数据所在的DataNode Host信息，以供缓
存未命中时FlashNode进行回源使用。
    >
    > Host信息需要按对应的就近读算法排序，FlashNode在加载数据时会根据Host信息
的顺序作为优先级与对应的DataNode交互。

4. 如果该FlashNode有对应数据，把数据直接返回给客户端；否则FlashNode根据
OpCacheRead请求中携带的Host信息进行数据回源。

5. Client/SDK向FlashNode请求数据出现失败，不会进行重试，立刻通过正常链路从
DataNode读取数据。

**涉及模块**:  SDK、FlashNode

## 数据缓存预热

数据缓存的预热与读的流程大致相同。不同FlashNode在处理预热时不需要向请求方返回
数据。FlashNode接到预热请求后立刻向请求方响应，然后后台进行数据的回源。预热在
SDK和FlashNode上均为后台异步操作。

1. 读端SDK根据Volume配置信息及缓存路径信息确定文件是否需要进入缓存链路。如果
需要进行缓存加速，在文件inode发生新的ExtentKey元数据提交后，需要对相关
ExtentKey涉及的FlashGroup进行预热通知。

2. ExtentKey提交后，SDK将ExtentKey按ExtentOffset进行4MB对其的拆分，并通
过一致性Hash计算为这些段进行寻址确定这些段相关FlashGroup。

    > OpCachePrepare请求的Arg字段编码携带数据所在的DataNode Host信息，以供
FlashNode进行回源使用。

4. FlashNode收到请求后立刻返回响应，检查本地缓存数据。若数据存在则重置涉及数
据块的TTL信息。若不存在则触发回源加载，使用OpCachePrepare请求中携带的
Host信息从DataNode加载数据。

**SDK/Client向FlashNode发起预读**


## 数据一致性

为了保证FlashNode缓存的数据和DataNode持久化的数据一致性，如果需要读加速的文件发生了修改写，则采用写时重定向(Redirect-On-Write)的方式完成修改写操作。

## 缓存数据管理策略

FlashNode基于TTL+LRU的双重机制管理缓存数据块。两种机制互相不冲突。

|     |                                                                                                                                                                                                          |
|-----|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TTL | 缓存数据块的正常生命周期管理，对超过一定时间未被访问的数据块进行清理。每次对数据块的访问均会对该数据块的TTL信息进行重置。<br> TTL信息可自定义, Client/SDK数据缓存读和预热请求中可作为参数传递。默认值为5min。 |
| LRU | 当存量缓存的空间使用已达到或接近上限，采用LRU策略对相对低频访问的数据块进行淘汰以释放空间存储新的缓存数据。                                                                                                |

## 集群缓存资源管理

### 虚拟FlashGroup

一致性哈希在哈希环中节点数量较少的情况容易出现偏斜的问题，节点在哈希环中$2^{32}$
个位置中分布并不均匀。FlashGroup作为作为FlashNode组数量较少，为减少偏斜可会FlashGroup进行一层映射，多个虚拟FlashGroup实际对应一个真实的FlashGroup。以此增加哈希环中FlashGroup数据量以减少偏斜程度。

$FG^1_1, FG^2_1, FG^3_1 \dots,FG^n_1 = FG_1 \supset \{FN_1, FN_2, FN_3, FN_4\}$

$FG^1_2, FG^2_2, FG^3_2 \dots,FG^n_2 = FG_2 \supset \{FN_5, FN_6, FN_7, FN_8\}$


### 成员分配

管理员通过Master API为指定FlashGroup增加或减少FlashNode。

1. 增加/减少指定Zone下制定数量的FlashNode

2. 增加/减少指定Host/ID的FlashNode。


一个FlashNode至归属于一个FlashGroup。

增加FlashNode的操作Master会从"未分配"的FlashNode资源池中选取符合要求的节点和FG进行关联，并将涉及的FlashNode从"未分配"资源池移至"已分配"资源池。

减少FlashNode的操作与增加相反，Master从FlashGroup关联的FlashNode中选择符合要求的节点，解除相关FlashNode与FlashGroup的关联并移至"未分配资源池"。

为了保证缓存加速机制与业务的高可用模式相匹配，即避免跨机房、跨区域访问，所属集群涉及的机房均需要部署FlashNode，且每个FlashGroup中的FllashNode需要包含所有机房

$North \supset \{Zone_1, Zone_2, Zone_3\}$

$South \supset \{Zone_4\}$

$Zone_1 \supset \{FN_1, FN_2, FN_3\}$

$Zone_2 \supset \{FN_4, FN_5, FN_6\}$

$Zone_3 \supset \{FN_7, FN_8, FN_9\}$

$Zone_4 \supset \{FN_{10}, FN_{11}, FN_{12}\}$

$FlashGroup_1 \supset \{FN_1, FN_2, FN_3, FN_4, FN_5, FN_6, FN_7, FN_8, FN_9, FN_{10}, FN_{11}, FN_{12}\}$

当前有两种就近读策略机制，分别是基于IP地址字节序距离计算的NearRead，以及更精确的ICMP探测分级。对分布式缓存有需求的搜索推荐以及广告业务均完成了异地多活升级，为了确保其在使用分布式换缓存的时候避免跨域区访问。如南方客户端向北方的FlashNode发起请求。

### 创建FlashGroup

FlashGroup由管理员通过Master的API手动创建。

为了确保新创建的资源未完成分配的FlashGroup影响缓存架构，FlashGroup包含一个用于表示自身是否被激活或启用的状态属性。

```go
type FlashGroupStatus int
const (
    FlashGroupStatus_Active FlashGroupStatus = ioat
    FlashGroupStatus_Inactive
)
```

新创建的FlashGroup状态为“未启用”状态。只有启用状态下的FlashGroup才会被加入到哈希环中参与寻址。Client/SDK在向Master请求FlashGroup视图时，Master永远只返回启用状态的FlashGroup。

### 切换FlashGroup状态

管理员可以通过Master的API切换制定FlashGroup的状态，这里的状态指FlashGroup是否启用的状态。

- 已启用: 已启用状态的FlashGroup会 出现在Client/SDK请求的FlashGroup视图中，参与寻址。

- 未启用: 未启用状态的FlashGroup不会出现在Client/SDK请求获取的FlashGroup视图中，不参与寻址。

### 删除FlashGroup

管理员通过Master的API移除指定FlashGroup。移除后，该FlashGroup将不会参与寻址，且该FlashGroup里的所有FlashNode将会被回收进入未分配资源池。"未分配"资源池中的FlashNode不会出现在Client/SDK拉取的FG与FN视图中。

### 注册FlashNode

FlashNode启动时自动向Master进行注册，FlashNode将自身的地址、端口、所属Zone信息通过Master的注册API加入集群资源池。Master将新注册的FlashNode放入"未分配"资源池，之后Master将与FlashNode保持心跳探活。

### 下线FlashNode

下线至将指定的FlashNode从集群中移除。移除后的FlashNode不会出现在资源池也不会出现在任何FlashGroup中。

FlashNode下线有两种途径：管理员手动下线，Master自动下线。

|                |                                                              |
|----------------|--------------------------------------------------------------|
| 管理手动下线   | 管理员可以通过Master API将指定Host/ID的FlashNode从集群移除。  |
| Master自动下线 | Master自动将超过一定时间均没有响应心跳的FlashNode从集群移除。 |


### 视图拉取

客户端拉取FGroup试图信息时，master控制具体返回哪些FGroup，可以返回集群内所有的FGroup，也可以返回部分FGroup(比如后期可能要考虑资源隔离，一些FGroup只属于部分volume)
# 二级缓存加速设计实现
## 架构图
![image](https://github.com/user-attachments/assets/2255a023-a988-427d-af2d-6ebfcf99001a)
## 缓存对象
* 如图最上层，二级缓存以某个Volume中一个文件的1M为独立缓存对象，即Block
* 各Block完全独立，在FlashNode目录中以${volume}/${inode}#${offset}#${version}（version在cubefs中还没用）方式存储
## 逻辑概念
**hashing ring**
* 一个集群（一组Master）组成一个一致性hash环
* hash环上的节点就是一个FlashGroup
**slot**
hash上的分组槽，实际上是crc32范围，用Block定位crc32（volume, inode, offset）
* 一个slot中只有一个FlashGroup，但一个FlashGroup可以在多个slot中
* slot不宜太少也不宜太多，需根据集群 flashnode 调整
**zone**
* 一个flashnode属于某个zone
* 一个flashgroup可管理多个zone
zone概念用于sdk的就近访问
**flashgroup**
* flashgroup由master持久化，由Cli 控制管理
* 一个flashgroup管理一组flashnode(cachenode)，可以是任意个flashnode
* 一个flashgroup中的每个flashnode可理解为缓存相同数据
* 一个flashnode可以同时并存于多个flashgroup
## 物理概念
flashnode 即Block存储的实际节点；使用tmfs把部分内存挂载为文件系统。
## 路由过程
```go
func ComputeCacheBlockSlot(volume string, inode, fixedFileOffset uint64) uint32 {
	volLen := len(volume)
	buf := make([]byte, volLen+16)
	copy(buf[:volLen], volume)
	binary.BigEndian.PutUint64(buf[volLen:volLen+8], inode)
	binary.BigEndian.PutUint64(buf[volLen+8:volLen+16], fixedFileOffset)
	return fastcrc32.Checksum(buf)
}
```
1. 文件以CACHE_BLOCK_SIZE   = 1 << 20对齐，赋值给字段FixedFileOffset
2. inode和FixedFileOffset为输入，经过ComputeCacheBlockSlot计算得到slotid
3. slotid在架构图中的hash环找到对应slot（真是创建的slot）范围，例如hash环中实际由1、200、1000、10000，slotid如果为250，落到200的slotid范围，200的slotid会对应到所属的flashgroup 
4. flashgroup信息包括了flash node信息，根据就近原则，读取或者写入
## 模块细则
### FlashNode
flashnode 启动时会自动注册到master
```go
配置文件
{
  "role": "flashnode",
  "listen": "17510",
  "prof": "17511",
  "consulAddr": "http://192.168.0.101:8500",
  "exporterPort": 9500,
  "logDir": "/cfs/log",
  "logLevel": "debug",
  "masterAddr": [
    "192.168.0.11:17010",
    "192.168.0.12:17010",
    "192.168.0.13:17010"
  ],
  "zoneName": "docker",
  "memTotal": 0,
  "memPercent": 0.5,
  "readRps": 512
}
```
**接口**
* Heartbeat 接master的心跳 （master）
* CachePrepare 预加载block （SDK）
* CacheRead 读缓存 （SDK）
* stat  查看缓存状态（CLI）
```go
root@8907f90540b4:/cfs/bin# ./cfs-cli flashnode httpStat 192.168.0.72:17510
{
  "NodeLimit": 512,
  "VolLimit": null,
  "CacheStatus": {
    "max_alloc": 6031013068,
    "has_alloc": 0,
    "used": 6701125632,
    "total": 6701125632,
    "hit_rate": 1,
    "evicts": 0,
    "num": 0,
    "capacity": 400000,
    "keys": []
  }
}
```
* evictVol 剔除某卷缓存 （CLI）
* evictAll 清理缓存
### Master
flashnode 和 flashgroup 都是通过raft持久化
FlashNode：
* Heartbeat   定时给flashnode发心跳 （FlashNode）
* Add  flashnode 注册接口 （FlashNode）
* Set 设置flashnode enable or not （CLI）
```go
root@8907f90540b4:/cfs/bin# ./cfs-cli flashnode set 192.168.0.72:17510 true
set flashnode:192.168.0.72:17510 enable:true success
```
* Remove 删除flashnode （CLI）
* List 列举（CLI）
```go
root@8a7166654ffd:/cfs/bin# ./cfs-cli flashnode list
[FlashNodes]
ZONE            ID            ADDRESS                 Active      Enable      FlashGroupID   ReportTime              HitRate     Evicts          Limit     
docker          1             192.168.0.71:17510      Yes         Yes         17             2024-01-23 17:17:58     100.00%     0               512       
docker          2             192.168.0.73:17510      Yes         Yes 
docker          3             192.168.0.72:17510      Yes         Yes         17             2024-01-23 17:17:58     100.00%     0               512       ```

* Get 查看（CLI）
```go
root@8a7166654ffd:/cfs/bin# ./cfs-cli flashnode info 192.168.0.71:17510
[FlashNode]
  ID                  : 1
  ADDRESS             : 192.168.0.71:17510
  VERSION             : 
  ZONE                : docker
  FlashGroupID        : 17
  ReportTime          : 2024-01-23 17:19:10.337623434 +0800 CST
  IsActive            : true
  IsEnable            : true
```
FlashGroup：
* Create 创建一个group，带slots（CLI）
```go
./cfs-cli flashgroup create
```
* Set 设置group状态（CLI）
```go
./cfs-cli flashgroup set 17 true //17 is the flash group id
```
* Remove 删除group （CLI）
* AddFlashNode 在某个group中添加flashnode（CLI）
```go
root@8a7166654ffd:/cfs/bin# ./cfs-cli flashgroup nodeAdd 17 --zone-name=docker --addr="192.168.0.71:17510"
[FlashGroup]
  ID                  : 17
  Slots               : [1 2 3 4 5 6 7]
  Status              : Inactive
  FlashNodeCount      : 1
```
* RemoveFlashNode 删除flashnode（CLI）
* Graph 展示（CLI）
```go
root@8a7166654ffd:/cfs/bin# ./cfs-cli flashgroup graph
[Flash Groups]
SLOT          ID            STATUS                Count     Ref       Proportion                                        
1             17            Active                3         7         .                                                 
2             17            Active                3         7         .                                                 
3             17            Active                3         7         .                                                 
4             17            Active                3         7         .                                                 
5             17            Active                3         7         .                                                 
6             17            Active                3         7         .                                                 
7             17            Active                3         7         ................................................. 
[FlashNodes Busy]
ZONE            ID            ADDRESS                 Active      Enable      FlashGroupID   ReportTime              HitRate     Evicts          Limit     
docker          1             192.168.0.71:17510      Yes         Yes         17             2024-01-23 17:04:04     100.00%     0               512       
docker          2             192.168.0.73:17510      Yes         Yes         17             2024-01-23 17:04:04     100.00%     0               512       
docker          3             192.168.0.72:17510      Yes         Yes         17             2024-01-23 17:04:04     100.00%     0               512       
[FlashNodes Idle]
ZONE            ID            ADDRESS                 Active      Enable      FlashGroupID   ReportTime              HitRate     Evicts          Limit     
```
* List 列举（CLI）
```go
root@8a7166654ffd:/cfs/bin# ./cfs-cli flashgroup list 
[Flash Groups]
ID        SLOTS                 STATUS                FlashNodeCount    
17        7                     Active                3                 
Slots:
num:1 slot:1 fg:17 percent:0.00000%
num:2 slot:2 fg:17 percent:0.00000%
num:3 slot:3 fg:17 percent:0.00000%
num:4 slot:4 fg:17 percent:0.00000%
num:5 slot:5 fg:17 percent:0.00000%
num:6 slot:6 fg:17 percent:0.00000%
num:7 slot:7 fg:17 percent:100.00000%
```
### SDK
**卷启用缓存**
```go
root@88b9850be91a:/cfs/bin# ./cfs-cli volume update ltptest --remoteCacheEnable=true 
Volume configuration changes:
 ……
  remoteCacheEnable          : false -> true
  remoteCachePath            : 
  remoteCacheAutoPrepare     : false
  remoteCacheTTL             : 0
  remoteCacheReadTimeoutSec  : 0
```

**slot的路由更新**
所有fg的slot按slot值混合排序
```go
func (rc *RemoteCache) updateFlashGroups() (err error) {
……
    for _, fg := range fgv.FlashGroups {
……
		sortedHosts := rc.ClassifyHostsByAvgDelay(fg.ID, fg.Hosts)

		flashGroup := NewFlashGroup(fg, sortedHosts)
		for _, slot := range fg.Slot {
			slotItem := &SlotItem{
				slot:       slot,
				FlashGroup: flashGroup,
			}
			newFlashGroups.ReplaceOrInsert(slotItem)
		}
	}
	rc.flashGroups = newFlashGroups
```
**zone、region划分**
```go
const (
	SameZoneRank ZoneRankType = iota
	SameRegionRank
	CrossRegionRank
	UnknownZoneRank
)

按zone region 分组探测flashnode状态
    sameZoneTimeout   = 400 * time.Microsecond
    SameRegionTimeout = 2 * time.Millisecond
```
## 使用示例
```go
./cfs-cli flashnode set 192.168.0.72:17510 true
./cfs-cli flashnode set 192.168.0.71:17510 true
./cfs-cli flashnode set 192.168.0.73:17510 true

./cfs-cli flashgroup create --slots  // 得到随机的slotid范围，到max-uint64，32个slot
（or    指定slot id 创建  ./cfs-cli flashgroup create --slots=1,2,3,400,450,500,6,7 ） // 例如得到groupid 17，建议初创、扩容用随机形式，热点处理用指定slot

./cfs-cli flashgroup set 17 true
./cfs-cli flashgroup nodeAdd 17 --zone-name=docker --addr="192.168.0.71:17510"
./cfs-cli flashgroup nodeAdd 17 --zone-name=docker --addr="192.168.0.72:17510"
./cfs-cli volume update ltptest --remoteCacheEnable=true // 正式启用

注意：
删除重新加入需要重启，不能直接flashgroup nodeAdd
./cfs-cli flashnode remove 192.168.0.72:17510
./cfs-cli flashgroup nodeRemove 17 --addr="192.168.0.72:17510"  
restart 重新注册新的flashnode id
./cfs-cli flashnode set 192.168.0.72:17510 true
./cfs-cli flashgroup nodeAdd 18 --zone-name=docker --addr="192.168.0.72:17510"
```
