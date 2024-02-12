Let's design the new architecture of CubeFS in the cloud. 

Goal: 
1, leverage the object storage like S3 to store file data
2, optimize write performance, in particular the WAL appending of LSM-based storage
3, still benefit from the read caching of the filesystem clients

Solutions:

the metadata subsystem + WAL nodes + S3

