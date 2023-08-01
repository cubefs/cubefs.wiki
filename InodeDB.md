The metadata subsystem redefined -- InodeDB

1, from totally in-memory to ram + disk

2, file/object attributes and tags

3, hybrid search, both lexical and semantic


Concepts of InodeDB

* spaces, shards, items. InodeDB is schemaless by design.
* CubeFS' volume/partition/inode/dentry => InodeDB's space/shard/item/link
* Item: ino (uint64) -> fields (attributes, tags, text chunks and embeddings, etc.), and shards are partitioned by the ino ranges. 
* Link: <parent ino, name> -> <child ino, ...>
* indexing and search, scalar + vector

InodeDB is a distributed document database specialized for the metadata subsystem of CubeFS - a cloud data lake, object store, or distributed filesystem. InodeDB is not a general-purpose key-value or relational database. 


Components of InodeDB

* shardserver
* master
* router




