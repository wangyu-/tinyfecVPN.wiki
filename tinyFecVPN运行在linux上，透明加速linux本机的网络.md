# 准备

按照这个方法清空本机的iptables规则（推荐）: 

https://github.com/wangyu-/tinyFecVPN/wiki/清空iptables的方法

安装好tinyFecVPN。(tinyFecVPN可以换成UDPspeeder+OpenVPN)

安装好udp2raw。(可选，鉴于运营商封udp这个问题比较普遍，建议配合udp2raw使用)

# 在VPS中运行

```
#开启ip forward:
echo 1 >/proc/sys/net/ipv4/ip_forward

#配置SNAT:
iptables -t nat -A POSTROUTING -s 10.222.0.0/16 -j SNAT --to-source 44.55.66.77     #10.222.0.0/16改成你的VPN的网段，44.55.66.77改成VPS的IP

#启动udp2raw服务
./udp2raw_amd64 -s -l0.0.0.0:9966 -r 127.0.0.1:8855 --raw-mode faketcp -a -k passwd

#启动tinyFecVPN服务
./tinyvpn_amd64 -s -l 127.0.0.1:8855 --sub-net 10.222.2.0 --tun-dev tun100 --report 10 -k 1234
```

# 在本地linux中运行

```
#运行udp2raw client

./udp2raw_x86 -c -r45.76.100.53:9966 -l 127.0.0.1:8855 --raw-mode faketcp  -a -k passwd

#运行tinyFecVPN client
./tinyvpn_x86 -c -r 127.0.0.1:8855 --sub-net 10.222.2.0 --tun-dev tun100 --keep-reconnect  --report 10 -k 1234

#配置路由规则
ip route add 44.55.66.77/32 via 192.168.99.1 dev eth0     #44.55.66.77改成你的VPS ip; 192.168.99.1改成你的网关(一般是路由器的ip); eth0 改成你的网卡
ip route add 0.0.0.0/1 via 10.222.2.1 dev tun100
ip route add 128.0.0.0/1 via 10.222.2.1 dev tun100
```
###### 可选命令
推荐用如下命令把tun100创建成持久型的tun设备。否则你重启tinyFecVPN后，tun100相关的路由规则会失效，需要重新添加。
```
#在运行tinyFecVPN前执行如下命令。只需执行一次，只要不重启就一直有效。
ip tuntap add tun100 mode tun
ifconfig tun100 up
```
(需要你检查自己的ip命令是否支持tuntap，如果不支持，需要安装完整版ip命令)

# 最终效果

linux本机的所有流量默认都会走tinyFecVPN。

# 注意

如果你要用tinyFecVPN访问第三方网站，需要自己编译无限制的tinyFecVPN server端。


