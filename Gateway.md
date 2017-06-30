#### LXC

The LXC needs access to the `ppp` device and the bridged connection.
```
lxc.cgroup.devices.allow = c 108:0 rwm
lxc.hook.autodev = sh -c 'mknod "$LXC_ROOTFS_MOUNT"/dev/ppp c 108 0'

lxc.network.2.type = veth
lxc.network.2.name = bridge
lxc.network.2.link = bridge
lxc.network.2.hwaddr = 02:00:0a:00:63:fe
```

#### Setup

```shell
apt-get install ppp iptables
```

Add the [DSL provider](OVH), `/etc/ppp/peers/ovh`:
```
plugin rp-pppoe.so bridge
user USERNAME
noauth
hide-password

persist
maxfail 0
holdoff 5

mtu 1492
mru 1492

default-asyncmap

noipdefault
defaultroute
replacedefaultroute

lcp-echo-interval 10
lcp-echo-failure 5

updetach
#nodetach
#debug
```

The DSL provider secret must be stored in `/etc/ppp/chap-secrets`:
```
# client server  secret   IP addresses
USERNAME *       PASSWORD *
```

Change `USERNAME` and `PASSWORD`.

Configure the bridging interface, `/etc/network/interfaces.d/bridge`:
```
auto bridge
iface bridge inet ppp
  # /etc/ppp/peers/$provider
  provider ovh

  # up the corresponding interface
  pre-up ip link set dev bridge up
  post-down ip link set dev bridge down

  # block incoming connections unless established
  post-up iptables -A INPUT -i ppp0 -m state --state RELATED,ESTABLISHED -j ACCEPT
  post-down iptables -D INPUT -i ppp0 -m state --state RELATED,ESTABLISHED -j ACCEPT
  post-up iptables -A INPUT -i ppp0 -j DROP
  post-down iptables -D INPUT -i ppp0 -j DROP

  # clamp the MSS corresponding to the MTU
  post-up iptables -A FORWARD -o ppp0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
  post-down iptables -D FORWARD -o ppp0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu

  # masquerade the outgoing traffic to ppp0
  post-up iptables -t nat -A POSTROUTING -o ppp0 -j MASQUERADE
  post-down iptables -t nat -D POSTROUTING -o ppp0 -j MASQUERADE

  # dns port forwarding
  post-up iptables -t nat -A PREROUTING -p udp -i ppp0 --dport 53 -j DNAT --to-destination 10.0.101.253:53
  post-down iptables -t nat -D PREROUTING -p udp -i ppp0 --dport 53 -j DNAT --to-destination 10.0.101.253:53
  post-up iptables -A FORWARD -p udp -d 10.0.101.253 --dport 53 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
  post-down iptables -D FORWARD -p udp -d 10.0.101.253 --dport 53 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
  post-up iptables -t nat -A PREROUTING -p tcp -i ppp0 --dport 53 -j DNAT --to-destination 10.0.101.253:53
  post-down iptables -t nat -D PREROUTING -p tcp -i ppp0 --dport 53 -j DNAT --to-destination 10.0.101.253:53
  post-up iptables -A FORWARD -p tcp -d 10.0.101.253 --dport 53 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
  post-down iptables -D FORWARD -p tcp -d 10.0.101.253 --dport 53 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT

  # http port forwading
  post-up iptables -t nat -A PREROUTING -p tcp -i ppp0 --dport 80 -j DNAT --to-destination 10.0.101.12:80
  post-down iptables -t nat -D PREROUTING -p tcp -i ppp0 --dport 80 -j DNAT --to-destination 10.0.101.12:80
  post-up iptables -A FORWARD -p tcp -d 10.0.101.12 --dport 80 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
  post-down iptables -D FORWARD -p tcp -d 10.0.101.12 --dport 80 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
  post-up iptables -t nat -A PREROUTING -p tcp -i ppp0 --dport 443 -j DNAT --to-destination 10.0.101.12:443
  post-down iptables -t nat -D PREROUTING -p tcp -i ppp0 --dport 443 -j DNAT --to-destination 10.0.101.12:443
  post-up iptables -A FORWARD -p tcp -d 10.0.101.12 --dport 443 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
  post-down iptables -D FORWARD -p tcp -d 10.0.101.12 --dport 443 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT

  # allow IP forwarding
  post-up sysctl -w net.ipv4.conf.ppp0.forwarding=1
  pre-down sysctl -w net.ipv4.conf.ppp0.forwarding=0
```

The other interfaces could be set to DHCP (unusual for a gateway but less hardcoded configuration), `/etc/network/interfaces.d/service`:
```
auto service
iface service inet dhcp
  # allow IP forwarding
  post-up sysctl -w net.ipv4.conf.service.forwarding=1
  pre-down sysctl -w net.ipv4.conf.service.forwarding=0
```

However the administrative interface shouldn't allow forwading.
