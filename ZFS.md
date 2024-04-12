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
### ZFS Read Amplification

zfs recordzie 1M	read 1MiB file
```
dd bs=4KiB	256x
dd bs=8KiB	128 x
dd bs=16KiB	64 x
dd bs=32KiB	32 x
dd bs=64KiB	16 x
dd bs=128KiB	8 x
dd bs=1024KiB	1 x

```
 1M recordsize and a 1M file, also means that every part of that file read, will fetch 1M.
So if you ask to fetch a file in 4K portions, those are seperate requests. It will basically fetch 1M for every 4K part-of-file requested.



