This article is just me trying to make sense out of a potential problem with Jool's pools.

This problem will not affect you if you're using one interface on each side of the NAT64 (i. e. one for IPv6, one for IPv4). At glance, this sounds like a very unreasonable limitation, so it looks like we're looking at a high priority bug.

On the other hand, the RFC looks pretty oblivious to this kind of setup and also to the pools' specific behaviour. Especially the IPv6 pool's. Are we really supposed to support this?

I think the problem stems from the fact that there is currently no link between IPv4 addresses and IPv6 prefixes.

# The problem

In the following diagram, when 1::1 sends a packet to 1.1.1.2, Jool picks the first available address it can find as the translated packet's source address. In this case, the answer returns with no problems:

![Single interface on each side](https://dl.dropboxusercontent.com/u/95836775/Jool/Issue67-1.svg)

When one adds a second IPv4 interface, the outcome depends on where the packet is routed to. Here, the communication is working correcly, but only because Jool just so happened to choose the correct source address.

![Request to first network](https://dl.dropboxusercontent.com/u/95836775/Jool/Issue67-2.svg)

In this last diagram, 2.2.2.2 doesn't know what to do with the answer because Jool again chose any available address. Unless address 1.1.1.1 runs out of ports, Jool will never use address 2.2.2.1:

![Request to second network](https://dl.dropboxusercontent.com/u/95836775/Jool/Issue67-3.svg)

# Workarounds

(These are all ideas; I haven't tested them yet.)

Option 1: Bridge the two IPv4 networks. This is pretty silly and perhaps not an option. The interface holding 1.1.1.1 will receive most of the traffic until 1.1.1.1 runs out of ports.

![Option 1](https://dl.dropboxusercontent.com/u/95836775/Jool/Issue67-4.svg)

Option 2: Add all the IPv4 addresses to all the IPv4 interfaces. This is a little smarter, I think. The two IPv4 networks are not connected, so because address mangling is going on, the nodes never realize there are duplicate names.

![Option 2](https://dl.dropboxusercontent.com/u/95836775/Jool/Issue67-5.svg)

Option 3: Let a router do the routing job. I feel this is a pretty good alternative, actually. Does it really have any disadvantages, other than being extra hardware?

![Option 3](https://dl.dropboxusercontent.com/u/95836775/Jool/Issue67-6.svg)

# Solution (proposal)

Allow the user to map IPv6 prefixes to IPv4 pool addresses.

In the following diagram, the 64:ff9b:: prefix is mapped to the 1.1.1.1 address, and the 64::10ca:: prefix is mapped to the 2.2.2.1 address.
So if a IPv6 node wants to talk to 2.2.2.2, it has to use prefix 64:10ca::.

![Proposal](https://dl.dropboxusercontent.com/u/95836775/Jool/Issue67-7.svg)

BIND seems to support mapping IPv4 networks to IPv6 prefixes, but I do not know ATM if this is because people has already run into this problem.
