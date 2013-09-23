# Content

***

***  UNDER CONSTRUCTION

***

# Introduction

The IETF has been working on the deployment of IPv6 to replace the current IPv4 protocol due to lack of IPv4 addresses and high demand for new devices, however until IPv6 completely supplants IPv4, a number of transition mechanisms are needed to enable IPv6-only hosts to reach IPv4 services and to allow isolated IPv6 hosts and networks to reach each other over IPv4-only infrastructure. 

ITESM and NIC professionals have worked together on the design of a Stateful NAT64 transition mechanism (JOOL v1.0) in order to allow the IPv6-IPv4 communication.  This document is intended to provide a general overview of Jool’s core features and specifications.

# Background

## IPv4 Address Depletion

Each node in a network, such as computers or printers, has assigned a unique IPv4 address that is used to communicate with other nodes on the same network. Normally this address is expressed in dotted decimal format (e.g. 192.168.0.1). Each part of the address or byte must contain a number in the range 0 to 255, so that the limit of possible directions is 4,294,967,296. 

While the primary reason for IPv4 address exhaustion is insufficient design capacity of the original Internet infrastructure, several additional driving factors have aggravated the shortcomings. Each of them increased the demand on the limited supply of addresses, often in ways unanticipated by the original designers of the network: Mobile devices, Always-on devices, Internet growth, Inefficient address use, etc.  Due to these problems temporary solutions arrived: NAT (Network, Address Translator) [2], however work began on a new Internet Protocol, namely IPv6.

## IPv6

Internet Protocol version 6 (IPv6) is the latest revision of the Internet Protocol (IP), the communications protocol that provides an identification and location system for computers on networks and routes traffic across the Internet. IPv6 was developed by the Internet Engineering Task Force (IETF) to deal with the long-anticipated problem of IPv4 address exhaustion. IPv6 is intended to replace IPv4, which still carries the vast majority of Internet traffic as of 2013. [1] 

## Transition mechanisms

Transition mechanisms are needed in order to communicate IPv6 to IPv4 networks.  Many of those mechanisms use tunneling to encapsulate IPv6 traffic within IPv4 networks. This is an imperfect solution, which may increase latency and cause problems with Path MTU Discovery.[3]

As IPv4 and IPv6 networks are not directly interoperable, these technologies are designed to permit hosts on either network to participate in networking with the opposing network. Some transition mechanisms are:

* Stateless IP/ICMP Translation
* 6rd
* DS-Lite
* Nat64

## NAT64 - Transition Mechanism

NAT means Network Address Translator, the 64 means the direction from IPv6 to IPv4. It is a transition mechanism which allows connectivity between clients IPv6 and servers IPv4. Usually, the communication is initiated from IPv6 client towards IPv4 server, however, if IPv4 client wants to communicate with IPv6 server, manual configuration is required, making this mechanism less attractive to provide IPv6 services towards IPv4 Internet. 

Very simplistic NAT64 setup can be thought as a network device (a router) with at least two interfaces. One of these interfaces is connected to an IPv4 network, and another is connected to an IPv6 network. The network is configured in a way that packets from the IPv6 network to the IPv4 network get routed through this router. The router itself performs all the necessary translations needed to transfer packets from the IPv6 network into the IPv4 network, and vice versa.

The translation isn't symmetric, as IPv6 address space is a lot larger than IPv4 address space (compare: 2128 for IPv6 and 232 for IPv4), so no one-to-one address mapping is possible. Therefore, in order to be able to perform the translation, NAT64 is required to keep the IPv6 to IPv4 address mapping. Such an address mapping is either statically configured by the system administrator (stateless translation), or (more frequently) is created automatically when the first packet from IPv6 network reaches NAT64 to be translated (stateful). After this address binding is created, packets can flow in both directions. Some Nat64 implementations are:

* Ecdysis, a NAT64 gateway, includes DNS64
* TAYGA, a stateless NAT64 implementation for Linux
* OpenBSD brings a packet filter capable of NAT64
* Jool, a RFC6146 implementation for Linux (stateful NAT64)

## Stateless vs Stateful

In (CISCO, 2011), it is found that the big difference with Stateful NAT64 is the elimination of the algorithmic binding between the IPv6 address and the IPv4 address. In exchange, is related to the creation of states, where each state represents connections between n-Clients IPv6 and 1-Server IPv4. There are two tables on a stateful configuration: BIB (Binding Information Base) and Session Tables. Each table has the information of the Source and the Destination, same as an IPv4-only network.

Stateless NAT64 is very effective and highly fail safe because more as a single-or multiple translators in parallel can be deployed and work all in parallel without a need to synchronize between the translation devices. The key to the stateless translation is in the fact that the IPv4 address is directly embedded in the IPv6 address. A limitation of stateless NAT64 is that only translates the IPv4 options that has a direct counterpart on the IPv6 protocol and does not translate any IPv6 extension header; however, this limitation is not significant in practice [4].

Different from stateful, the addresses between IPv4 and IPv6 can be algorithmically mapped so that there is no need to keep state for any translation slot between IPv4 and IPv6, and then a one-to-one relationship is built. This mapping algorithm requires the IPv6 hosts be assigned specific IPv6 addresses, using manual configuration or DHCPv6.

Summarizing what has been above describe, next there is a table with the description of the features.

![Stateful vs Stateless](http://s23.postimg.org/pnfirximj/image.png)

# Jool - NAT64

## Specifications

### Configurability

### Reliability

### Functionality  

### Performance


## Requirements

## References

1. David Frost (20 April 2011). "Ipv6 traffic volumes going backwards". iTWire. Retrieved 19 February 2012.
2. Srisuresh, P., & Holdrege, M. (1999, August). IP Network Address Translator (NAT) Terminology and Considerations. Internet Engineering Task Force, Request for Comments 2663.
3. "RFC 6343–Advisory Guidelines for 6to4 Deployment". Tools.ietf.org. Retrieved 20 August 2012.
4. CISCO. (2011, July). NAT64—Stateless versus Stateful. Retrieved from CISCO: http://www.cisco.com/en/US/hmpgs/index.html



***

***  UNDER CONSTRUCTION

***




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