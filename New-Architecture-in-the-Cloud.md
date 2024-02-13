
Let's design the new architecture of CubeFS in the cloud.

Goal:

leverage the object storage like S3 to store file data
optimize write performance, both sequential and random write, a particular case is that the WAL appending should be fast enough for database workload
still benefit from the read caching of the filesystem clients


the proposed new architecture: the metadata subsystem (RAM) + write buffering nodes (SSD) + async merging nodes (compute)


if random write or WAL records are directly uploaded onto S3, the performance may be bad.


related work: open-source filesystems on top of S3