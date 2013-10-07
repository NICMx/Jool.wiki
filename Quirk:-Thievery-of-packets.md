If Jool gets to translate a packet, then the packet skips a lot of Linux's network infrastructure.

TODO - put here maps of a packet's typical route inside the kernel with and without Jool.

There are two reasons why this is done, the second one being more decisive:

## 1: The defrag module

To avoid fragmentation during IPv4 pre-routing. More info [here](https://github.com/NICMx/NAT64/wiki/Quirk:-The-iptables-Conundrum).

## 2: Netfilter assumes no layer-3 translation

The thing with the above diagrams is that one would hope that the boxes were protocol-independent. For example, once a packet abandons the PREROUTING box, one would wish that the routing box would read the packet and figure whether it's supposed to look into the IPv4 routing tables or the IPv6 ones.

However, that is not the case; the nature of NAT64 is a little too intrusive for Netfilter. There is one road map inside the kernel **per** network protocol. If a IPv4 packet enters the PREROUTING chain, then a IPv4 packet is expected to come out of the chain. This is very easy to prove, so I'll waste a bit of space here:

-----------------------------

(The following code was extracted from the 3.4.62 version of the kernel.)

The IPv4 PREROUTING modules are called during the `ip_rcv()` function from ip_input.c:

```c
int ip_rcv(...)
{
	...
	return NF_HOOK(NFPROTO_IPV4, NF_INET_PRE_ROUTING, skb, dev, NULL,
		       ip_rcv_finish);
}
```

The `NF_HOOK` macro iterates over every module and calls `ip_rcv_finish()` after they have all returned success. The first thing that `ip_rcv_finish` does is

```c
const struct iphdr *iph = ip_hdr(skb);
```

(Where `skb` is the packet)

That is, it _assumes_ there's a IPv4 header in the packet and obtains it to handle several of its fields. If it finds a IPv6 header instead, undefined behavior will happen.

Conversely, if the packet is IPv6, different (yet somewhat mirrored) functions are called:

```c
int ip6_input(struct sk_buff *skb)
{
	return NF_HOOK(NFPROTO_IPV6, NF_INET_LOCAL_IN, skb, skb->dev, NULL,
		       ip6_input_finish);
}
```

And somewhere inside of `ip6_input_finish()`:

```c
	const struct ipv6hdr *hdr;
	hdr = ipv6_hdr(skb);
```

-----------------------------

So with or without defrag dilemma, Jool absolutely has to prevent the kernel from seeing the mangled packets.
