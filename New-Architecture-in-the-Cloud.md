Let's design the new architecture of CubeFS in the cloud. 

Goal: 
* leverage the object storage like S3 to store file data
* optimize write performance, in particular the WAL appending of LSM-based storage
* still benefit from the read caching of the filesystem clients

Solutions:

the metadata subsystem + WAL nodes + S3

