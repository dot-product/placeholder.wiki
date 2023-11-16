#### Design Goals


#### Architecture

**Server**


**Client**

- client is aware of all server ips
- store keys using consistent hash based method
- get(key) path
- put(key) path


**Server Restart & Persistency**

- It creates memory map file before it restarts