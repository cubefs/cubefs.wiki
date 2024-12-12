# 编译生成 fsck 工具及清理垃圾数据操作指南
## 编译生成 fsck 工具
- **编译命令**：`make fsck`
- **二进制位置**：生成的二进制文件位于`cubefs/build/bin`目录下

## 清理垃圾数据原理
通过获取所有元数据上记录的数据块信息以及所有数据节点上的数据块信息，对比两者，找出在元数据中不存在的数据块，将其判定为垃圾数据并进行清理。

## 清理垃圾数据流程
1. **获取所有元数据上数据块信息**
    - **命令**：`./cfs-fsck gc getMpExtents volName localDir/gc --master 127.0.0.1:17010 --mport 17220 --concurrency 10`
    - **参数说明**：
        - `volName`：要释放垃圾数据的卷名。
        - `localDir`：本地目录，用于保存下载下来的元数据信息，建议空间足够大（100G 以上），最好使用 ssd 盘。
        - `--concurrency`：获取元数据的并发数。
        - `--mport 17220`：固定值。
2. **获取所有 dp 上的数据块信息**
    - **命令**：`./cfs-fsck gc getDpExtents volName localDir/gc "2023-12-10 00:00:00" --master 127.0.0.1:17010 --dport 17320`
    - **参数说明**：
        - `"2023-12-10 00:00:00"`：获取数据块截止时间戳，建议比当前时间提前 2 周左右，例如`"2024-11-07 00:00:00"`。
        - `localDir/gc`：需与上一步保持一致。
        - `--dport 17320`：固定值。
3. **计算垃圾数据信息**
    - **命令**：`./cfs-fsck gc calcBadExtents volName normal localDir/gc --master 127.0.0.1:17010 --concurrency 64`
    - **参数说明**：
        - 各参数参考上述说明。
        - `--concurrency 64`：计算并发度。
4. **清理垃圾数据**
    - **命令**：`./cfs-fsck gc cleanBadExtents volName normal localDir/gc localBackDir/backup --master 127.0.0.1:17010 --from-dp 0`
    - **参数说明**：
        - `backDir/backup`：清理的数据在本地的备份目录，如果数据量较大，建议使用共享存储。
        - `--from-dp 0`：从哪个 dp 开启清理，0 代表清理整个卷。
        - 其他参数同上。
5. **数据恢复（误删数据时使用）**
    - **命令**：`./cfs-fsck gc rollbackBadExtents volName normal backDir/backup --master 127.0.0.1:17010 --dp 19`
    - **参数说明**：
        - `--dp 19`：指定恢复哪个 dpid 的数据。如果发现误删数据，可以用此命令将业务数据从本地拷贝到 datanode 上，恢复业务。

**注意事项**：该操作步骤经内部使用未发现问题，但在实际操作中仍需谨慎，因为涉及到数据清理，存在一定风险，尤其是经过外部删除的数据，可能会导致数据丢失等问题。 