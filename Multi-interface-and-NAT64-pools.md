	NOTE: This tutorial is obsolete and we'll leave it up for a while just in case anyone bookmarked.
	Go to https://github.com/NICMx/NAT64/wiki/NAT64-Pools for the new version.

This is a slightly more complex, alternative scenario. Make sure you've read [the first tutorial](https://github.com/NICMx/NAT64/wiki/Getting-Started), please.

Now that we've seen Jool working, let's throw in some more dedicated hardware (i. e. more network interfaces):

![Network design](https://dl.dropboxusercontent.com/u/95836775/Jool/Tut2-network.png)

The NAT64 will be servicing two different IPv6 networks and two different IPv4 networks. We'll assume they are one node each with nothing behind, and as such they can treat Jool as a gateway for all their traffic.

In a more realistic situation, these nodes will probably be routers servicing other networks. You have to configure them normally; eg. node A will forward traffic meant for the 1.1.1.0/24 network through its eth0 interface.

But we'll keep it dead-simple for now:

Node A:

```bash
$ service network-manager stop
$ ifconfig eth0 1.1.1.11 netmask 255.255.255.0 up
$ ip route add default via 1.1.1.10 dev eth0
```

Node B:

```bash
$ service network-manager stop
$ ifconfig eth0 2.2.2.11 netmask 255.255.255.0 up
$ ip route add default via 2.2.2.10 dev eth0
```

Node C:

```bash
$ service network-manager stop
$ ifconfig eth0 add c0ca::11/96 up
$ ip route add default via c0ca::10 dev eth0
```

Node D:

```bash
$ service network-manager stop
$ ifconfig eth0 add baca::11/96 up
$ ip route add default via baca::10 dev eth0
```

Now's a good time to explain the concept of pools.

The standard assumes the NAT64 has a number of addresses to work with. When a IPv6 packet arrives from the right side of the diagram, Jool has to strip its addresses off and add some IPv4 ones.
* The destination address is computed by stripping off the prefix from the original packet's destination address (i. e. 64:ff9b::192.168.1.2 becomes 192.168.1.2).
* The source address cannot follow the same procedure because you can't infer a IPv4 address you can write back to from an arbitrary IPv6 address (the source address has no prefix).

So Jool is expected to pick an address from its own interfaces and use it as the source address.

Now, you'd have a huge problem if you let Jool pick and use any of your node's addresses because you'd effectively deprive the node of connectivity; the NAT64 module would steal and attempt to translate all traffic meant for its own node. This is fine if you don't use the Jool machine for anything else, but in real life you'll eventually want to (say) ssh it or use it to discover its neighbours and you won't be able to do it if all of its address are being hogged up by Jool.

So what you do is separately set up an address for the node (we call it "node address" here) and one or more addresses for the NAT64 function (the module's "pool" of addresses).

In the diagram above, we chose addresses ending in .10 as the node addresses and the ones ending in .2 as pool addresses. The node address has to be the interface's main address and Jool has to pick the virtual ones. First let's configure the interfaces:

Node N64:

```bash
$ service network-manager stop
$ # Interface towards node A.
$ ifconfig eth0 1.1.1.10 netmask 255.255.255.0 up   # node address
$ ifconfig eth0:1 1.1.1.2 netmask 255.255.255.0 up  # Virtual/Jool/pool address.
$ # Interface towards node B.
$ ifconfig eth1 2.2.2.10 netmask 255.255.255.0 up   # node address
$ ifconfig eth1:1 2.2.2.2 netmask 255.255.255.0 up  # Virtual/Jool/pool address.
$ # Interface towards node C.
$ ifconfig eth2 add c0ca::2/96 up
$ # Interface towards node D.
$ ifconfig eth3 add baca::2/96 up
```

Registering the virtual interfaces is not actually a requirement of Jool; Linux has to know it so it can answer [ARP requests](http://en.wikipedia.org/wiki/Address_Resolution_Protocol).

This is the reason why we didn't need the virtual interfaces in the previous tutorial; the pool addresses were in separate networks, so the leaf nodes didn't need to ask anyone's MAC addresses because they thought their target nodes were very far away (and their default gateways would take care of the details). In the current situation the pools are in the same networks, so the NAT64 machine has to answer ARP requests intended for its pool.

To sum things up, if you can afford to have pools with "alien" addresses (i. e. as in the previous tutorial), you can get away with no virtual interfaces. Pools in the same network might sit better with most people and configurations though, since they make the NAT64 look like some average node in the network. We have yet to hear more opinions, though.

Now, the Jool dance (Still node N64):

```bash
$ modprobe ipv6
$ sysctl -w net.ipv4.conf.all.forwarding=1
$ sysctl -w net.ipv6.conf.all.forwarding=1
$ sysctl -w net.ipv4.conf.all.log_martians=1
$ sudo ethtool --offload eth0 tso off ufo off gso off gro off lro off
$ sudo ethtool --offload eth1 tso off ufo off gso off gro off lro off
$ sudo ethtool --offload eth2 tso off ufo off gso off gro off lro off
$ sudo ethtool --offload eth3 tso off ufo off gso off gro off lro off
```

This time we're not using the default pool, so we have to specify it during insertion:

```bash
$ modprobe jool pool4=1.1.1.2,2.2.2.2
```

If your pings work, so does your TCP and UDP traffic:

![Ping to 1.1.1.11](https://dl.dropboxusercontent.com/u/95836775/Jool/Tut2-ping1.png)

![Ping to 2.2.2.11](https://dl.dropboxusercontent.com/u/95836775/Jool/Tut2-ping2.png)

Now we can finally start talking about the NAT64's multiport situation.

One thing to note: The NAT64 only has one IPv4 pool, and there is no real link between its addresses and the interfaces' addresses (especially considering that you can run the module without virtual interfaces). This means that nothing will ensure that packets destined to B will use 2.2.2.2 as source address; they can very well use 1.1.1.2, so you need to consider this when you design your network.

More details [here](https://github.com/NICMx/NAT64/wiki/Issue-%2367-%28I-think%29).

The RFC is rather vague regarding this behaviour. If you think it should be changed, please [post an issue](https://github.com/NICMx/NAT64/issues?state=open) or mail me (jool@nic.mx).

Thanks.