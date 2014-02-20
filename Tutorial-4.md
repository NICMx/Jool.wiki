# DNS64

	Warning:
	This tutorial uses domain names which we haven't finished reserving yet.
	They should be ready by 2014-02-26. Until then, the digs will not work.
	In the meantime, you might just want to grasp the general idea.

## Index

1. [Introduction](#introduction)
2. [Network](#network)
3. [Configuration](#configuration)
 1. [BIND](#bind)
 2. [Jool](#jool)
 3. [Nodes](#nodes)
4. [Outcome](#outcome)

## Introduction

We're pretty much done with Jool. This final part will focus on DNS, the last key to have a fully-sensical NAT64 installation.

Any correct DNS64 implementation is supposed to work; this tutorial will use BIND. I expect you to be already familiarized with DNS and have at least an idea of what BIND's configuration looks like.

Make sure to have this knowledge under your belt already:

* [Tutorial 1](Tutorial-1)
* [Tutorial 2](Tutorial-2)
* [Tutorial 3](Tutorial-3)

## Network

![Fig.1 - Setup](https://dl.dropboxusercontent.com/u/95836775/Jool2/tut4-setup.svg)

We'll just build on top of the arrangement from the previous tutorial. Though note that the outermost networks have been connected and merged to their respective internets. And I removed the adresses from the diagram because they're no longer very relevant.

Remember that though Jool and the DNS64 are portrayed as separate nodes, there's nothing preventing you from joining them in a single machine.

## Configuration

### BIND

First, I will clarify what we want to achieve.

`example.com` is a domain that is available from both the IPv4 and the IPv6 internets, and hence it has both kinds of records:

```bash
$ dig example.com A
(...)
;; ANSWER SECTION:
example.com.		66029	IN	A	93.184.216.119
(...)

$ dig example.com AAAA
(...)
;; ANSWER SECTION:
example.com.		86040	IN	AAAA	2606:2800:220:6d:26bf:1447:1097:aa7
(...)
```

`nat64-tutorial.mx` is an example of a domain available only from IPv4:

```bash
$ dig nat64-tutorial.mx A
(...)
;; ANSWER SECTION:
nat64-tutorial.mx.	66029	IN	A	10.2.245.110
(...)

$ dig nat64-tutorial.mx AAAA
(...)
;; AUTHORITY SECTION:
nat64-tutorial.mx.	240	IN	SOA	potato.mx. hostmaster.jool.mx. 2013070801 3600 900 604800 1800
(...)
```

There's no need for an IPv6 node to access `example.com` via the NAT64. On the other hand, `nat64-tutorial.mx` cannot be accessed from IPv6 without one.

In other words, we want the DNS64 service to return `2606:2800:220:6d:26bf:1447:1097:aa7` when asked for the AAAA record of `example.com` (which is what it normally does), and `64:ff9b::10.2.245.110` (i.e. the prefix plus the IPv4 address) when asked for the AAAA record of `nat64-tutorial.mx` (which is the whole NAT64 hack).

First, have a working BIND server. On Ubuntu, the only thing you have to do (assuming you don't already have one) is run

```bash
user@B:~# apt-get install bind9
```

The most basic configuration is very minimalistic. In order to turn on DNS64, the options section from the named.conf file (in my case, `/etc/bind/named.conf.options`) is the only one in which statements must be updated:

```
options {
	(...)

	# Listening on IPv6 is off by default.
	# This is the only option dns64 depends on.
	listen-on-v6 { any; };

	# This is the key. Note that you can write multiple of these if you need
	# more IPv6 prefixes.
	dns64 64:ff9b::/96 {
		# Options per prefix (if you need them) here.
		# More info here: https://kb.isc.org/article/AA-01031
	};
};
```

And remember to reload.

```bash
user@B:~# sudo service bind9 restart
```

That's it!

### Jool

The NAT64 doesn't need to be aware of the DNS64 because domain names are completely transparent to it. Hence, J doesn't need to be altered in any way from [what has already been configured](Tutorial-2).

### Nodes

Any IPv6 node which needs to access IPv4-only content _should_ use the DNS64 as its default name server.

(I put emphasis on "should" because recall that the DNS only eases people's lives. I you don't use a DNS, you can still access content via IP addresses directly, just like in the previous tutorial.)

## Outcome

From one of those IPv6 nodes:

```bash
$ dig example.com AAAA
(...)
;; ANSWER SECTION:
example.com.		86040	IN	AAAA	2606:2800:220:6d:26bf:1447:1097:aa7
(...)

$ dig nat64-tutorial.mx AAAA
(...)
;; AUTHORITY SECTION:
nat64-tutorial.mx.	86040	IN	AAAA	64:ff9b::a02:f56e
(...)
```

If you sniff the traffic, you should see packets towards `example.com` on R, and packets towards `nat64-tutorial.mx` via S:

![Fig.2 - Arrows](https://dl.dropboxusercontent.com/u/95836775/Jool2/tut4-arrows.svg)

Happy ending!

Criticize by [contacting us](mailto:jool@nic.mx) or by [posting an issue](https://github.com/NICMx/NAT64/issues).
