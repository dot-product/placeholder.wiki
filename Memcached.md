Memcached is a simple, open-source software package that exposes data in RAM to clients over the network


#### Design Goals


#### Architecture

#### Server


**Memory Management**

*  key, a value, and metadata. 
* Item size can vary from a few bytes to over 100 KB, heavily skewed toward smaller items
* a naive memory allocation scheme could result in significant memory fragmentation. 
* Memcached adopts a slab allocation technique, in which memory is divided into slabs of different sizes. The slabs in a class store items whose sizes are within the slab’s specific range. 
* A newly inserted item obtains its memory space by first searching the slab class corresponding to its size. If
this search fails, a new slab of the class is allocated from the heap. 
* When an item is deleted from the cache, its space is returned to the appropriate slab, rather than the heap. Memory is allocated to slab classes based on the initial workload and its item sizes, until the heap is exhausted. 

**Server Restart & Persistency**

- It creates memory map file before it restarts

#### Client

- client is aware of all server IPs
- use consistent hashing [9] to select a unique server per key
- get(key) path
- put(key) path


