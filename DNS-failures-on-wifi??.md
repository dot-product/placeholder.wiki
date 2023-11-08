Not able to open any of office links when i connect to vpn over my wifi, same vpn connection works when i switch to mobile data. This issue started randomly

### Reason
We use DHCP and get routes and ns configs from vpn server when we connect to office vpn  and resolv.conf is in stub mode( it is managed by systemd-resolvd)

```
/etc/resolv.conf -> /etc/static/resolv.conf -> /run/systemd/resolve/stub-resolv.conf

```
when i do dig <fqdn> it gets timeout msg ``` ;; communications error to 127.0.0.53#53: timed out ```

systemd-resolvd listens on 127.0.0.53:53 and answers dns reqs if the data is present in its cache otherwise it checks ns servers. it was logging ```DNSSEC validation failed for question <fqdn> IN A: failed-auxiliary``` msg continuously. on my host DNSSEC is set to ```
DNSSEC=allow-downgrade```. 

### Sol
One way to make this work is by setting ```DNSSEC``` to ```"false"``` in ```/etc/systemd/resolved.conf.d/dnssec.conf```

I use nixos so need to make below changes to my nix code
```
services.resolved = {
	enable = true;
	dnssec = "false";
  };


sudo nixos-rebuild dry-build --flake './mynix/nixos#venky'
sudo nixos-rebuild switch --flake './mynix/nixos#venky'


```
Even systemd-resolvd advices to disable dnssec [nixpkgs : systemd-resolved](https://github.com/NixOS/nixpkgs/blob/master/nixos/modules/system/boot/resolved.nix#L68)

***
### Dig+
DNSSEC works on public-private key based encryption, suspecting either my isp dns server key has expired or some issue with inter ns server, what is it?? 