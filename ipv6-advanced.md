# non-NAT ipv6 VPN
In this article, we will setup a VPN with public ipv6 address.

assume you have already set up a tinyfecVPN connection:
```
#server side
./tinyvpn -s -l 0.0.0.0:30000 --sub-net 10.0.2.0 --tun-dev tun100

#client side
tinyvpn_mips24kc_be  -c -r44.55.66.77:3000 --sub-net 10.0.2.0 --tun-dev tun100
```

bandwagonhost VPS is used as an example. Though bandwagonhost VPS gives you a `/64` block, it only allows you to use 3 
 ipv6 addresses. Nevertheless, we only need 2 to get it work.  

This article may not work with other VPS providers.

### prepare

config two ip address at VPS's control page: 
```
#this should be the default one, you'd better not change it
2607:8700:aabb:ccdd::
#this is the new one you assigned
2607:8700:aabb:ccdd::2
```
reboot to let the change take effect.

delete one ip addres from the default interface, bc we want to use it for our VPN client
```
ip addr del 2607:8700:aabb:ccdd::2 dev venet0
```

### run at server side
```
ip -6 addr add 2607:8700:aabb:ccdd::10/64 dev tun100   # is just any unused ip in the `/64` block, its doesnt need to be configured in the web control page, and it doesnt need to be route-able/accessable
sysctl -w net.ipv6.conf.all.forwarding=1
```

### run at client side
```
ip -6 addr add 2607:8700:aabb:ccdd::2/64 dev tun100
ip -6 route add default via 2607:8700:aabb:ccdd::10
```
### Other

Maybe you also need this at server side or both sides
```
ip6tables -I INPUT -p ipv6-icmp -j ACCEPT
ip6tables -I OUTPUT -p ipv6-icmp -j ACCEPT
ip6tables -I FORWARD -p ipv6-icmp -j ACCEPT
```

### Done
Done. Now the client `2607:8700:aabb:ccdd::2` is reachable publicly.
