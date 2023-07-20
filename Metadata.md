the metadata subsystem redefined - InodeDB

1, from totally in-memory to ram + disk

2, embeddings of file content stored in inode for vector search

3，file/object attributes and tags


Concepts of InodeDB

* <parent ino, name> -> child ino
* ino -> document (attributes, tags, texts and embeddings, et al) 
* vector -> ino

InodeDB is a specialized document database enhanced with vector search. 


Inodes are partitioned by the ino range, and the partitions are replicated via multiraft.


