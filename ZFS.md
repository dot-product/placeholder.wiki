### what is ZFS

https://openzfs.org/wiki/Documentation/Read_Write_Lecture

- Pooled storage : filesystem + volume manager
- always consistent on disk ( no fsck, ever)
- universal - file, block, NFS, SMB, iSCSI, FC, ...





![Screenshot_20240412_100822](https://github.com/dot-product/placeholder/assets/26038478/806fd412-63d5-4918-a9cc-3237bd13e3df)

![Screenshot_20240412_100137](https://github.com/dot-product/placeholder/assets/26038478/1d9a2c61-96f1-49bb-bf58-d190ddad6454)



### SPA - Storage Pool Allocator

- responsible managing disks
- storage block allocations
- ZIO (ZFS I/O Scheduler)
- VDEV/RAIDZ






### ZFS admin Pointers

- zdb  -bb to get block statistics
- The short version is ZFS has "primarycache" (aka ARC) and "secondary cache" (aka L2ARC)
- Zfs dedup is memory intensive application, turn it off(with caution).
- One can tune zfs_arc_min and zfs_arc_max to give consistent memory allocations to zfs
- 

```
zpool status -D
  pool: hadoop
 state: ONLINE
config:

        NAME        STATE     READ WRITE CKSUM
        hadoop      ONLINE       0     0     0
          vdb       ONLINE       0     0     0

errors: No known data errors

 dedup: no DDT entries



```

