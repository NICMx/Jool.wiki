Welcome to the ITESM-NAT64 team wiki! Here you can find some information on Jool, an implementation of RFC6146 (stateful NAT64). We aim to be 100% 6146-compliant, though at the moment we're three features away from the goal. We're missing the following:

* [Fragmentation](https://github.com/NICMx/NAT64/issues/59) (Jool mostly drops fragments).
* [Filtering rules] (https://github.com/NICMx/NAT64/issues/41).
* [Simultaneous open of TCP connections] (https://github.com/NICMx/NAT64/issues/58).

If you already know NAT64, [here](https://github.com/NICMx/NAT64/wiki/Getting-Started) is how to get the software running. Otherwise here's an introduction:

# FAQ

(TODO - I'm  not digging these answers; they need more material.)

** What is NAT64? **

NAT64 is a translation mechanism, meant to allow IPv6 and IPv4 networks to coexist and interact with each other. The concept is similar to NAT in that a node hides a network behind a single or few addresses; it is different in that the network being hidden is IPv6.

For further reading please refer to [http://en.wikipedia.org/wiki/NAT64](http://en.wikipedia.org/wiki/NAT64) or the [RFC itself](http://tools.ietf.org/html/rfc6146)

** Why NAT64? **

Because it adds no overhead to the packets, thus improving the performance of the communication, making the router's work easier and faster. Even though you will need a device to act as the NAT64 and the DNS64 (though the latter could be installed in the same device), this transition mechanism doesn't require drivers to be installed on the clients thus making the deployment easier, and the only overhead in the communication is that the packets have to be translated in the device.

** Why stateful? **

Stateless NAT64 demands that you have an IPv4 address for every IPv6 node you want translated. Though this has some benefits, such as being faster, it sort of defeats the purpose of IPv6.
With stateful NAT64 a single IPv4 addresses can be used by several IPv6 nodes.