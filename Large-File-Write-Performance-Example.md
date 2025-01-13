Here’s the English version of the provided content:

### Configuration

- **Master**: 3 containers
- **MetaNode**: 3 nodes
- **DataNode**: 3 nodes (mixed deployment of meta and data)

#### Configuration Details

| Component | Configuration                          |
|:----------|:--------------------------------------|
| CPU       | Intel(R) Xeon(R) Gold 6330 CPU @ 2.00GHz |
| Memory    | 512GB                                 |
| NIC       | ConnectX-5                            |

### Disk Performance

#### fio Commands

Test commands:

```bash
fio --directory=/mnt/cubefs --direct=0 --thread --rw=write --ioengine=libaio --bs=32K --size=10G --name=mytest --numjobs=1
fio --directory=/mnt/cubefs --direct=0 --thread --rw=read --ioengine=libaio --bs=32K --size=10G --name=mytest2 --numjobs=1
fio --directory=/mnt/cubefs --direct=0 --thread --rw=write --ioengine=libaio --bs=128K --size=10G --name=mytest3 --numjobs=1
fio --directory=/mnt/cubefs --direct=0 --thread --rw=read --ioengine=libaio --bs=128K --size=10G --name=mytest4 --numjobs=1
```

#### Direct Disk Write Results

| IO Type | Block Size | Result        |
|:--------|:-----------|:-------------|
| write   | 32k       | 2063 MiB/s   |
| read    | 32k       | 1129 MiB/s   |
| write   | 128k      | 2799 MiB/s   |
| read    | 128k      | 1138 MiB/s   |

This format should clearly present the data. If there are any other adjustments needed, please let me know!

#### Mounted Point Write Results

| IO Type | Block Size | Result        |
|:--------|:-----------|:-------------|
| write   | 32k       | 550 MiB/s    |
| read    | 32k       | 1020 MiB/s   |
| write   | 128k      | 978 MiB/s    |
| read    | 128k      | 1010 MiB/s   |

If you need further modifications or assistance, feel free to ask!