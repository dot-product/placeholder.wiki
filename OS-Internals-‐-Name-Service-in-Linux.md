# Name Service

* Computers work on numbers and every object in the operating system is denoted by a number. 
* For example all users are represented by unique identifiers(UIDs) and file systems have inodes to track file content.In contrast to computers, humans are good at remembering strings. we can easily remember names of users rather than their UIDs. 
* Linux provides different services to map object names to corresponding numbers

| Object Name | Object Id | Local  | Remote |
|-------------|-----------|-------- | ------ |
| User name   |  UID       | /etc/passwd | LDAP |
| User Group  |  GID        | /etc/group | LDAP |
| Host Name   |  IP address | /etc/hosts | DNS  |

### nscd (name service cache daemon )

* If any application or even kenel module want to know id of object it has to read corresponding file.
* nscd provides caching for accesses of the [passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html), [group(5)](https://man7.org/linux/man-pages/man5/group.5.html),[hosts(5)](https://man7.org/linux/man-pages/man5/hosts.5.html) [services(5)](https://man7.org/linux/man-pages/man5/services.5.html) and netgroup databases through standard _libc_
       _interfaces_, such as [getpwnam(3)](https://man7.org/linux/man-pages/man3/getpwnam.3.html), [getpwuid(3)](https://man7.org/linux/man-pages/man3/getpwuid.3.html), [getgrnam(3)](https://man7.org/linux/man-pages/man3/getgrnam.3.html),
       [getgrgid(3)](https://man7.org/linux/man-pages/man3/getgrgid.3.html), [gethostbyname(3)](https://man7.org/linux/man-pages/man3/gethostbyname.3.html), and others.

* config file for this deamon /etc/nscd.conf

```bash
 strace -t  id venky
10:56:23 execve("/run/current-system/sw/bin/id", ["id", "venky"], 0x7fff8d54b190 /* 88 vars */) = 0
10:56:23 brk(NULL)                      = 0xdc3000
10:56:23 mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7fa063a86000
                    = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\v\0\0\0\7\0\0\0passwd\0", 19, MSG_NOSIGNAL, NULL, 0) = 19
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 recvmsg(3, {msg_name=NULL, msg_namelen=0, msg_iov=[{iov_base="", iov_len=7}, {iov_base="", iov_len=8}], msg_iovlen=2, msg_controllen=0, msg_flags=MSG_CMSG_CLOEXEC}, MSG_CMSG_CLOEXEC) = 0
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\0\0\0\0\6\0\0\0venky\0", 18, MSG_NOSIGNAL, NULL, 0) = 18
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\6\0\0\0\2\0\0\0\350\3\0\0d\0\0\0\6\0\0\0\f\0\0\0"..., 36) = 36
10:56:23 read(3, "venky\0x\0venky\0/home/venky\0/run/c"..., 58) = 58
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\0\0\0\0\6\0\0\0venky\0", 18, MSG_NOSIGNAL, NULL, 0) = 18
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\6\0\0\0\2\0\0\0\350\3\0\0d\0\0\0\6\0\0\0\f\0\0\0"..., 36) = 36
10:56:23 read(3, "venky\0x\0venky\0/home/venky\0/run/c"..., 58) = 58
10:56:23 close(3)                       = 0
10:56:23 openat(AT_FDCWD, "/nix/store/m71p7f0nymb19yn1dascklyya2i96jfw-glibc-2.39-52/share/locale/locale.alias", O_RDONLY|O_CLOEXEC) = 3
10:56:23 fstat(3, {st_mode=S_IFREG|0444, st_size=2998, ...}) = 0
10:56:23 read(3, "# Locale name alias data base.\n#"..., 4096) = 2998
10:56:23 read(3, "", 4096)              = 0
10:56:23 close(3)                       = 0

10:56:23 fstat(1, {st_mode=S_IFCHR|0600, st_rdev=makedev(0x88, 0x6), ...}) = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\1\0\0\0\5\0\0\0001000\0", 17, MSG_NOSIGNAL, NULL, 0) = 17
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\6\0\0\0\2\0\0\0\350\3\0\0d\0\0\0\6\0\0\0\f\0\0\0"..., 36) = 36
10:56:23 read(3, "venky\0x\0venky\0/home/venky\0/run/c"..., 58) = 58
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\f\0\0\0\6\0\0\0group\0", 18, MSG_NOSIGNAL, NULL, 0) = 18
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 recvmsg(3, {msg_name=NULL, msg_namelen=0, msg_iov=[{iov_base="", iov_len=6}, {iov_base="", iov_len=8}], msg_iovlen=2, msg_controllen=0, msg_flags=MSG_CMSG_CLOEXEC}, MSG_CMSG_CLOEXEC) = 0
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\3\0\0\0\4\0\0\000100\0", 16, MSG_NOSIGNAL, NULL, 0) = 16
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\6\0\0\0\2\0\0\0d\0\0\0\0\0\0\0", 24) = 24
10:56:23 read(3, "users\0x\0", 8)       = 8
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\17\0\0\0\6\0\0\0venky\0", 18, MSG_NOSIGNAL, NULL, 0) = 18
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\3\0\0\0", 12) = 12
10:56:23 read(3, "d\0\0\0\1\0\0\09\0\0\0", 12) = 12
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\3\0\0\0\4\0\0\000100\0", 16, MSG_NOSIGNAL, NULL, 0) = 16
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\6\0\0\0\2\0\0\0d\0\0\0\0\0\0\0", 24) = 24
10:56:23 read(3, "users\0x\0", 8)       = 8
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\3\0\0\0\2\0\0\0001\0", 14, MSG_NOSIGNAL, NULL, 0) = 14
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\6\0\0\0\2\0\0\0\1\0\0\0\1\0\0\0", 24) = 24
10:56:23 readv(3, [{iov_base="\6\0\0\0", iov_len=4}, {iov_base="wheel\0x\0", iov_len=8}], 2) = 12
10:56:23 read(3, "venky\0", 6)          = 6
10:56:23 close(3)                       = 0
10:56:23 socket(AF_UNIX, SOCK_STREAM|SOCK_CLOEXEC|SOCK_NONBLOCK, 0) = 3
10:56:23 connect(3, {sa_family=AF_UNIX, sun_path="/var/run/nscd/socket"}, 110) = 0
10:56:23 sendto(3, "\2\0\0\0\3\0\0\0\3\0\0\00057\0", 15, MSG_NOSIGNAL, NULL, 0) = 15
10:56:23 poll([{fd=3, events=POLLIN|POLLERR|POLLHUP}], 1, 5000) = 1 ([{fd=3, revents=POLLIN|POLLHUP}])
10:56:23 read(3, "\2\0\0\0\1\0\0\0\17\0\0\0\2\0\0\09\0\0\0\2\0\0\0", 24) = 24
10:56:23 readv(3, [{iov_base="\v\0\0\0\6\0\0\0", iov_len=8}, {iov_base="networkmanager\0x\0", iov_len=17}], 2) = 25
10:56:23 read(3, "nm-openvpn\0venky\0", 17) = 17
10:56:23 close(3)                       = 0
10:56:23 write(1, "uid=1000(venky) gid=100(users) g"..., 77uid=1000(venky) gid=100(users) groups=100(users),1(wheel),57(networkmanager)
) = 77
10:56:23 close(1)                       = 0
10:56:23 close(2)                       = 0
10:56:23 exit_group(0)                  = ?
10:56:23 +++ exited with 0 +++


```
