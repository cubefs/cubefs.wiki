# cube_torch模块简介

这是一个pytorch训练框架加速软件,旨在优化在分布式文件存储上训练pytorch模型的训练速度。在大量图片训练场景中,由于本地存储空间限制,不得不采用分布式文件系统存储训练数据,但这将使训练数据读写变慢。业界的分布式文件系统对小文件读写效率很低。所以开发此软件,针对大量小文件训练场景,在pytorch框架下实现很高的训练速度。

由于pytorch 迭代速度较快，并且cube_torch 和cubefs进行深度绑定。 因此该软件并不侵入pytorch的代码。 用户使用较为简单，并不需要改变用户的训练代码

# cube_torch 技术亮点:

*  训练速度高: 针对大量的小文件训练场景，让AI的训练速度和本地NVME速度一样快。 
*  简单易用: 用户不需要改变自己的训练代码，仅需要加入`import cube_torch`的字样，并设置几个环境变量即可进行加速。
*  适用范围广: 适用于所有的pytorch的训练模型。 

```python
import cube_torch
```

# cube_torch加速原理：
当pytorch训练框架需要从分布式文件存储读取文件时,通过修改pytorch的文件读取流程,会提前30秒将要读取的文件列表下载到内存中。当pytorch真正需要读取文件时,直接从内存中读取文件,而不是从磁盘中读取,从而减少磁盘延迟,实现对训练模型更快的迭代速度。



## 1.现有pytorch的训练文件读取流程:
![](https://github.com/cubefs/cubefs/assets/47099843/2c27d688-ec26-4996-b6f7-963643e60ed4)

文件读取的延迟会影响深度学习框架训练模型的速度。磁盘读取小文件存在较高的延迟,这会降低训练速度。相比之下,将文件提前读取到内存中可以有效减少读取延迟,从而提升训练速度。

* 分布式存储对小文件读取的延迟一般在300微秒左右,而本地NVME介质的小文件读取延迟约为5微秒。分布式存储与本地NVME读写效率的差距会使得在包含大量小图片文件的图像数据集训练场景中训练速度较低。
* 每个worker节点每次需要从存储介质读取一个batch的文件,常见batch大小为1024个文件。如果其中一个文件的读取延迟较高,整个batch训练所需时间会相应增加。这就会影响pytorch框架下模型训练的效率。
* 由于GPU为深度学习模型提供很高的计算能力,但与此相比,分布式存储小文件读取效率较低且不稳定。这会增加训练图计算的等待时间,从而直接影响pytorch框架下模型训练的效率。

业界部分分布式存储软件，对于AI训练框架，采用如下几种优化:

* 利用操作系统文件缓存对已经训练过的数据集第一个epoch读过的文件进行加速,但此方法也存在缺陷:
    1. 第一个epoch的速度比本地读慢近2/3;    
    2. 当训练集图像数超过1亿张时,第二个epoch训练无法利用缓存,因为第一个epoch缓存的文件在linux pagecache中已失效。所以此方法不适用于大规模图像数据集。
* 利用RDMA网络技术进行优化,仅对文件读取进行网络传输层的优化, 文件读取延迟约为100微秒,但仍高于本地NVME的5微秒。此外,要求分布式存储软硬件完全支持RDMA,其成本比普通网络传输要高。
* 通过RDMA和GDS技术简化文件读取流程,减少了内核中数据的复制开销。但存储端小文件读取延迟(如100us)仍远高于内核拷贝时间(1us),无法从根本上解决训练速度受限于分布式存储小文件读取延迟 dieser问题。

基于以上的Pytorch的IO训练流程，  cube_torch 将采用全新

## 2.引入cube_torch 加速包改造后的pytorch的训练文件读取流程

![](https://github.com/cubefs/cubefs/assets/47099843/940214d6-edc2-4c45-a7fe-e02440261b99)

如上图所示: 
*  cubeMultiProcessDataLoader类将把整个训练集的文件列表均匀分发给所有dataloader worker进程。
*  dataloader worker将需要训练的文件名按照batch取出来，放入一个共享的待训练文件队列中train_index_queue,如果该队列已满,则dataloader worker会被阻塞等待。
*  dataloader worker直接从/dev/shm 下读取训练文件。 如果读不到则读取cubefs的数据

那么/dev/shm 下的数据是从哪儿来的呢？
![](https://github.com/cubefs/cubefs/assets/47099843/950d855b-4896-4a28-8321-def67829d8e9)

如上图所示：
* cubeMultiProcessDataLoader 在启动的时候会 启动一个进程池preloadworkers
* preloadworkers 会消费 待训练文件队列train_index_queue，从cubeFS上读取文件内容，并拷贝到/dev/shm
* /dev/shm下的文件，会自动清理已经访问过的文件。





# cube_torch发版进度预期
预期9月份发布cube_torch 软件加速包

# cube_torch使用方式
1. 安装`cube_torch`: 通过pip3安装库`cube_torch`到开发环境。(`pip3 install cube_torch`)
2. 引入`cube_torch`: 在训练代码的开始处， 加入： `import cube_torch`
3. 在训练代码的开始处，加入：`os.environ["CubeFS_ROOT_DIR"] = "/home/guowl/testdata"`  环境变量
4. 判断`cube_torch` 是否成功引入，查看日志是否有:*cube_torch success import* 的字样

# cube_torch 在imagenet的模型加速效果如下：


# cube_torch未来展望








