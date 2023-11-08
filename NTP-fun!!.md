
ntp fun!!

### Reason 

We use internally managed ntp servers to sync clock on all infra nodes, this ntp servers list(ntp1, ntp2) is configured through puppet(```/etc/ntp.conf```). One fine day, ops team stopped primary ntp server and our servers started drifting slowly. The fun part is they did not make required config change on ntp2 so that it can sync with ntp.org 

```ntpq -np``` shows remote ntp server list and the sync status. 
```
ntp1 --> ntp.org
ntp2 --> ntp1
```

it was very strange that ntp2's remote is ntp1 and ntp1 was stopped without making required changes on ntp2. 

### Sol

after starting primary ntp server which syncs with ntp.org resolved the drift

### DDs

- Any alternatives to ntp
- How global ntp servers handle the traffic