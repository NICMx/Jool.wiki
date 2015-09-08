So I decided to sit down an finally think more about [this question](https://github.com/NICMx/NAT64/issues/67#issuecomment-25844333).

(If you're wondering: I don't remember what I meant by "it's because IPv4 NAT also masks its own packets". It makes no sense to me right now.)

I started reading the MASQUERADING code in Linux and I stumbled upon this [beautiful comment](http://lxr.free-electrons.com/source/net/netfilter/nf_nat_core.c#L314):

	This is only required for source (ie. NAT/masq) mappings.
	So far, we don't do local source mappings, so multiple
	manips not an issue.

It got me wondering... so what is Linux doing to prevent local services and masquerade mappings on the same port from clashing?

<del>The answer is _not much, apparently_. If a connection and a mapping have the same source port, the second one is ignored silently.</del> http://unix.stackexchange.com/questions/224737

--------------------------------------------------

I made two experiments. This is the network for both of them:

	        [private network]     [public network]
	    a -------------------- r ----------------- b
	192.168.0.5     192.168.0.1|192.0.2.1       192.0.2.8

_a_'s default gateway is _r_. _r_ has IPv4 forwarding active and the following iptables rule:

	iptables -t nat -A POSTROUTING -p TCP -j MASQUERADE --to-ports 50000

The intent is, anything TCP from _a_ will be masked as 192.0.2.1 using _r_'s port 50000.

--------------------------------------------------

I published a TCP service on port 60000 on _b_ using `nc -4l 192.0.2.8 60000`.

Then I opened a connection from _a_: `nc -4 192.0.2.8 60000`

- _a_ started sending packets that looked like this: `192.168.0.5#53269 -> 192.0.2.8#60000`.
- _r_ translated that into `192.0.2.1#50000 -> 192.0.2.8#60000`.

I then tried to open the following client on _r_: `nc -4 192.0.2.8 60000 -p 50000`. I sent messages, nothing happens. No packets can be seen on _r_'s Wireshark.

Because the masquerade rule exists, or at least because it's active, I would have expected _r_'s `nc` to fail with the error message "nc: Address already in use", which is what happens if I bind two `nc`s to the same port.

--------------------------------------------------

I then waited a while so conntrack's mapping would die.

The second experiment consisted in me trying to open _r_'s client first. _r_ starts talking to _b_ just fine.

If the kernel comment above is current, I would guess the masquerade rule is not being used. However, if it is, I would expect the same result since it would be attempting to mask 192.0.2.1#50000 with the same 192.0.2.1#50000.

Personally, I feel the absolute correct behaviour would be a failure; the port is already reserved. But I guess this would make a mess out of masquerading when the user does not provide --to-ports; all of _r_'s ports would be monopolized by the masquerading.

But then, if I then open the connection from _a_, the packets are ignored. _a_'s SYNs arrive at _r_, but they aren't answered, not even by ICMP errors. I don't know if this is because _r_ knows it ran out of masquerading ports (which would imply the kernel comment is incorrect) or because Linux is just flat-out confused (it technically masks the port but the already established connection somehow interferes).

Either way, I feel the kernel's behaviour is wrong. I could accidentally configure a port for both masquerading (particularly, by not specifying --to-ports during the iptables rule) and a service, and the kernel will drop connections silently (ICMP errors would help, I think). <del>I also don't see any of this documented anywhere</del>.

<del>I guess it's because you don't normally publish services on routers (not true maybe on DHCP and/orDNS)</del>. But then again, would it hurt the kernel to "borrow" the port from the TCP port pool when it becomes either masqueraded or "actively" masqueraded?

> The Linux implementation uses no privileged ports for masquerading to avoid interfering with 'regular' connections to these ports. Masquerading usually uses ports in the upper range, in Linux this range starts at port 61000 and ends at 61000+4096, which is the default and can easily be changed by editing linux/include/net/ip_masq.h. This also shows that the Linux implementation by default only allows 4096 concurrent connections. To allow masqueraded connections on ports outside of such a port range requires keeping and managing even more information about the state of connections. Linux, for example, simply treats all packets with destination IP = local IP and destination port is inside the range used for masquerading , as packets that have to be demasqueraded, i.e. they are answers to packets that have been masqueraded on their way out.
> (http://hasenstein.com/linux-ip-nat/diplom/node4.html)

(Crap. Linux's assumptions do not blend well with NAT64.)

--------------------------------------------------

<del>Anyway. What this all means is that it looks like we should be able to remove Stateful NAT64's constraint of two separate addresses without too much fuss. Even though I feel it's plainly wrong</del>.

<del>The reason why Stateful Jool requires a separate address is so it won't interfere with local connections. But Linux's masquerade NAT doesn't care about it, so I guess it's natural for Jool to not care either</del>.

<del>... Hmmmmmmmmmmmmmmmmmm. Guess I'm going to drop some mails on the kernel mailing list before I originally expected</del>.

Looks like pool4 will have to let the user specify the ports usable by translation. This doesn't look too bad.