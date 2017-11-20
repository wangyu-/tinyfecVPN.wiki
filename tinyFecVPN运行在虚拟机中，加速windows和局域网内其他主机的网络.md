# 准备

下载这个LEDE镜像，用virtualBox载入:

https://github.com/wangyu-/udp2raw-tunnel/releases/download/20171108.0/lede-17.01.2-x86_virtual_machine_image.zip

按照这个方法清空虚拟机中的iptables规则: 

https://github.com/wangyu-/UDPspeeder/wiki/清空iptables的方法

在虚拟机中安装好tinyFecVPN。

# 在VPS中运行

```
#开启ip forward:
echo 1 >/proc/sys/net/ipv4/ip_forward

#配置SNAT:
iptables -t nat -A POSTROUTING -s 10.222.0.0/16 -j SNAT --to-source 44.55.66.77

#启动tinyFecVPN服务
./tinyvpn_amd64 -s -l 0.0.0.0:8855 --sub-net 10.222.2.0 --tun-dev tun100  -k1234
```

# 在虚拟机中运行

```
#开启ip forward:
echo 1 >/proc/sys/net/ipv4/ip_forward
iptables -P FORWARD ACCEPT

#配置SNAT:
iptables -t nat -A POSTROUTING -i eth0 -o tun100 -j MASQUERADE

#启动tinyFecVPN服务
./tinyvpn_amd64  -c  -r 44.55.66.77:8855 --sub-net 10.222.2.0 --tun-dev tun100  -k1234

#配置路由
ip route add 45.76.100.53/32 via 192.168.99.1 dev eth0
ip route del default
ip route add default via 10.222.2.1 dev tun100
```