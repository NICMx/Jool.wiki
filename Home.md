Welcome to the ITESM NAT64 team wiki!

This is a project that is currently under development for our final project oriented course at ITESM.
You may find more information about the project soon.

Cheers!

# FAQ
**What is NAT64?**

NAT64 is a mechanism to provide communication between IPv6 clients and IPv4 servers. It works very similarly to NAT, regarding it creates mappings with IP's and port numbers, but the difference is that the mechanism also supports translation between the protocols.

For further reading please refer to [http://en.wikipedia.org/wiki/NAT64](http://en.wikipedia.org/wiki/NAT64) or the [RFC itself](http://tools.ietf.org/html/rfc6146)

**Why IPv6?**

Because IPv4 is a very old protocol, and misses many features IPv6 does have. But more importantly, the available IPv4 addresses are becoming very scarce and it will be necessary to change to IPv6. That's why projects like this one exist; To ease the transition.

**Why NAT64?**

Because it adds no overhead to the packets, thus improving the performance of the communication, making the router's work easier and faster. Even though you will need a device to act as the NAT64 and the DNS64 (though the latter could be installed in the same device), this transition mechanism doesn't require drivers to be installed on the clients thus making the deployment easier, and the only overhead in the communication is that the packets have to be translated in the device.