# RDMA模块简介

RDMA意为远程直接地址访问，即本端节点可以像访问本地内存一样，绕过复杂的TCP/IP网络协议栈直接读写远端内存。RDMA技术可以用于构建高性能的存储网络，提供低延迟和高带宽的存储访问，因此为了提高CubeFS在大模型场景中的写入速度，开发了RDMA模块以减少cpu消耗，加速数据传输和降低通信延迟，并优先解决写入流程。

# RDMA技术优势:

*  零拷贝：应用程序可以在不涉及网络软件堆栈的情况下执行数据传输。数据直接发送和接收到缓冲区，而无需在网络层之间复制。
*  内核旁路：应用程序可以直接从用户空间执行数据传输，无需内核参与。用户空间直接将数据发送或接收任务添加到硬件任务队列，然后通过硬件中断(DoorBell)通知硬件进行处理。
*  无需CPU参与：应用程序可以访问远程内存，而不消耗远程服务器中的任何 CPU 时间。远程内存服务器将在没有远程进程（或处理器）的任何干预的情况下被读取。而且，远程CPU的缓存不会被所访问的内存内容填满。内存操作都是由DMA控制器处理，不需要CPU参与。

# CubeFS RDMA方案设计：
为了适配GDS场景，控制消息（固定长度的消息头和响应消息）使用send和recv这一组操作实现，而数据载荷部分是数据传输的主要内容，所以使用read和write这类对端无感知的操作来实现， 在客户端数据写入流程中，由接收消息头的一端主动到另一端拉取数据；而在客户端数据读取流程中，由接收消息头的一段主动将数据写到远端。

## 1.客户端写数据到服务端流程:


* client先向dataNode leader发送（rdma send）RequestHeader，其中包含了数据内存地址和秘钥等信息。
* dataNode leader接收（rdma recv）对端发送的RequestHeader。
* dataNode leader根据RequestHeader中的Size从内存池上分配一块内存，并在该内存上读取（rdma read）客户端数据内存中的数据。
* dataNode leader读取成功后，写磁盘持久化。同时向两个dataNode follower也发送（rdma send）RequestHeader。
* 两个dataNode follower接收（rdma recv）对端发送的RequetsHeader。
* 两个dataNode follower根据RequestHeader中的Size从内存池上分配一块内存，在该内存上读取（rdma read）dataNode leader上的数据。
* 两个dataNode follower读取成功后，写磁盘持久化。完成之后将保存数据的内存放回内存池。
* 两个dataNode follower向dataNode leader发送（rdma send）响应，以告知dataNode leader该块内存上的数据已被处理完毕。
* dataNode leader接收（rdma recv）到两个dataNode follower的响应之后，确认该块内存上的数据已被处理完毕，将保存数据的内存放回内存池。
* dataNode leader向客户端发送（rdma send）响应。
* 客户端接收（rdma recv）到dataNode leader的响应之后，确认数据内存上的数据已写入成功dataNode。


## 2.客户端从服务端读数据流程：


* 客户端先向dataNode leader发送（rdma send）RequestHeader，其中包含数据内存地址和秘钥等信息。
* dataNode leader接收（rdma recv）对端发送的ReuqestHeader。
* dataNode leader根据RequestHeader中的Size从内存池上分配一块内存，并从磁盘中读取数据到该内存中。
* dataNode leader将发送内存中的数据写入（rdma write）到客户端数据内存中。
* dataNode leader写入成功后，向客户端发送（rdma send）响应。
* 客户端接收（rdma recv）到dataNode leader的响应之后，确认数据内存已成功读取到数据。