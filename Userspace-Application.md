# Index

1. [--pool6](#wiki---pool6)
2. [--pool4](#wiki---pool4)
3. [--bib](#wiki---bib)
4. [--session](#wiki---session)
5. [--filtering](#wiki---filtering)
6. [--translate](#wiki---translate)

# Introduction

This is what you can do with the userspace application under the [usr/](https://github.com/NICMx/NAT64/tree/master/usr) folder.

Generate the binaries by typing the following:

```
# apt-get install libnl-3-dev
NAT64-master$ cd usr
NAT64-master/usr$ make
```

The makefile doesn't currently contain a way to install the application, so in the meantime you might just execute the generated binaries by typing `./jool <commands>` in the usr/ folder. Sorry, the installation is covered by [issue #76](https://github.com/NICMx/NAT64/issues/76), and we expect to collapse its [development](https://github.com/NICMx/NAT64/tree/issue75) by 2014-02-26.

libnl-3-dev is a framework the application depends on. That `apt-get` line, of course, is good only if you use that particular packet manager; your mileage might vary. As of 2014-01-21, [this](http://www.carisma.slowglass.com/~tgr/libnl/) is libnl's website.

# --pool6

Syntax:

	jool --pool6 [<operation>] [--prefix <prefix>]

Arguments:

	<operation> := --display | --count | --add | --remove
	<prefix> := <prefix address>/<prefix length>

Description:

Interacts with Jool's IPv6 pool. The pool dictates which packets coming from the IPv6 side are processed; if an incoming packet's destination address has one of the IPv6 prefixes, the packet is translated. Otherwise it is handed to the kernel to either be forwarded in some other way or handed to the upper layers.

About the operations:

* Using `--display`, the application prints Jool's current prefixes. The `--prefix` parameter is ignored. This is the default operation.
* Using `--count`, Jool prints the number of prefixes in the database. The `--prefix` parameter is ignored.
* Using `--add`, Jool adds the `--prefix` prefix to the pool.
* Using `--remove`, Jool deletes the `--prefix` prefix from the pool.

Examples:
```bash
# Display the current prefixes.
jool --pool6
# Display only the prefix count.
jool --pool6 --count
# Remove the default prefix.
jool --pool6 --remove --prefix 64:ff9b::/96
# Return the default prefix.
jool --pool6 --add --prefix 64:ff9b::/96
```

# --pool4

Syntax:

	jool --pool4 [<operation>] [--address <IPv4 address>]

Arguments:

	<operation> := --display | --count | --add | --remove

Description:

Interacts with Jool's IPv4 pool. The pool dictates which packets coming from the IPv4 side are processed; if an incoming packet's destination address is listed in the pool, the packet is translated. Otherwise it is handed to the kernel to either be forwarded in some other way or handed to the upper layers.

About the operations:

* Using `--display`, the application prints Jool's current addresses. The `--address` parameter is ignored. This is the default operation.
* Using `--count`, Jool prints the number of addresses in the pool. The `--address` parameter is ignored.
* Using `--add`, Jool adds `<IPv4 address>` to the pool.
* Using `--remove`, Jool deletes `<IPv4 address>` from the pool.

Examples:
```bash
# Display the current addresses.
jool --pool4
# Display only the address count.
jool --pool4 --count
# Remove one of default addresses.
jool --pool4 --remove --address 192.168.2.2
# Return the address.
jool --pool4 --add --address 192.168.2.2
```

# --bib

Syntax:

	jool --bib [<operation>] <protocols> [--bib4 <bib4>] [--bib6 <bib6>]

Arguments:

	<operation> := --display | --count | --add | --remove
	<protocols> := [--tcp] [--udp] [--icmp]
	<bib4> := <IPv4 address>#(<port> | <ICMP identifier>)
	<bib6> := <IPv6 address>#(<port> | <ICMP identifier>)

Description:

Interacts with Jool's Binding Information Base (BIB). Records in this database map IPv6 transport addresses (of the IPv6 nodes the NAT64 is servicing) with their current IPv4 transport address (from the NAT64's pool). For example, if you see the following output:

```bash
$ jool --bib --tcp
TCP:
[Dynamic] 4.4.4.4#44 - 6::6#66
  (Fetched 1 entries.)
```

Then some node from the IPv4 side is chatting 6::6 on port 66 using the TCP protocol. Jool is fooling the IPv4 node into thinking that 6::6#66's address is 4.4.4.4 on port 44. If you want more details on the relationship (such as the IPv4 node's address), head over to [--session](#wiki---session).

The BIB is a very fundamental aspect of stateful NAT64. If you want Jool to be able to translate a packet stream, then you need a corresponding record in the BIB.  
When translating from IPv6 to IPv4, Jool has enough information to create bindings on its own. As such, you do not need to create manual bindings for traffic IPv6 nodes are going to start.  
Jool cannot create entries when traffic is started from IPv4 because there's not enough information to create the record. If IPv4 nodes are supposed to be able to start communication (e.g. you want to publish an IPv6 node's service to the IPv4 world) then you need to create manual bindings ([here's the walkthrough](Static-Bindings)).

(When I say "start communication" I mean the first packet in a stream. If the IPv4 node is going to answer a request emitted by an IPv6 node, it counts as a packet from the same stream. Hence you don't need static BIB entries for these.)

Jool automatically kills dynamic entries once their sessions expire; Jool never automatically kills static entries. Both kind of entries can be deleted manually.

The database consists of three separate tables; one for TCP bindings, one for UDP bindings, and one for ICMP bindings. As a result, if you add an entry (e.g. `66::66#6 <-> 44.44.44.44#4`) manually to one of the tables (e.g. TCP), then Jool will not attempt to translate a first IPv4 request to the same address#port and different protocol (e.g. 44.44.44.44#4 on UDP).

About the operations:

* Using `--display`, the application prints Jool's current BIB. `--bib6` and `--bib4` are ignored. This is the default operation.
* Using `--count`, Jool prints the number of BIB entries per table. `--bib6` and `--bib4` are ignored.
* Using `--add`, Jool adds the entry resulting from the `--bib6` and `--bib4` parameters to the BIB. Note that the `--bib4` component is an address assigned to the NAT64, so make sure you have added it to the [IPv4 pool](#wiki---pool4).
* Using `--remove`, Jool deletes the entry. Since both components are unique across all entries from the same table, you only need to supply one of the --bib* arguments.

About the protocols:

The command will only affect the tables mentioned by these parameters.

Examples:

```bash
# Display only the TCP and the UDP tables.
jool --bib --display --tcp --udp
# Display the number of entries in the TCP and ICMP tables.
jool --bib --count --tcp --icmp
# Add an entry to the UDP table.
jool --bib --add --udp --bib6 6::6#66 --bib4 4.4.4.4#44
# Remove the entry we just added.
jool --bib --remove --udp --bib6 6::6#66
```

You might ask:

**Since the session tables contain all the information from the Binding Information Bases (BIB) and more, what's the point of the BIBs?**

From the user's perspective, the difference between BIB entries and session entries is meaningful because each of them is queried for their particular reasons:

- You want to query the BIBs when you want to know the IPv4 name the NAT64 has assigned to each of your IPv6 nodes.
- You want to query the session tables when you want to know who exactly is chatting your IPv6 nodes.

That is by far the most important distinction.

Another one is that if we merged the BIB entries into the session entries, the implementation of static BIB entries would be pretty awkward because they often don't have sessions associated with them.

# --session

Syntax:

	jool --session [<operation>] <protocols>

Arguments:

	<operation> := --display | --count
	<protocols> := [--tcp] [--udp] [--icmp]

Description:

Sessions mostly exist so the NAT64 can decide when BIB entries should die. You can also use them to know exactly who is speaking to your IPv6 nodes. In a future release you will also be able to [define filtering policies based on them](https://github.com/NICMx/NAT64/issues/41).

When you create a static BIB entry, it's normally because you want to publish a service to the IPv4 network. Several IPv4 nodes might then talk to your server at the same time, and because the entry only stores local IPv4 address, they will all use the same one. For each BIB entry, there are one or several session entries. Each session entry describes one connection.

You can use this command to get details on each connection's relevant members.

About the operations:

* Using `--display`, the application prints Jool's current sessions. This is the default operation.
* Using `--count`, Jool prints the number of sessions per table.

About the protocols:

The command will filter out the tables not mentioned in this list.

Examples:

```bash
# Display only the ICMP table.
jool --session --display --icmp
# Same, shorter version.
jool --session --icmp
# Same, shorter+ version.
jool -si
# We don't need every entry, just print the size of the database.
jool --session --count
```

# --filtering

Syntax:

	jool --filtering <flag key> <new value>

Description:

These are several values that affect the way Jool behaves during the ["Filtering and Updating" step](http://tools.ietf.org/html/rfc6146#section-3.5). This step happens while packets are being processed, and its purpose is to _drop_ packets on certain circumstances and _update_ the database so future packets can be identified.

The following flag keys are available:

Flag | Name | Type | Default | Description
---- | ---- | ---- | ------- | -----------
--dropAddr | Address-dependent filtering | Boolean | OFF | If this is OFF, then IPv4 nodes might be able to initiate sessions to IPv6 nodes if Jool already has mappings involving those particular IPv6 nodes.<br />Turn `--dropAddr` ON to wreck any attempts of IPv4 nodes to initiate communication to IPv6 nodes.<br />Of course, this will not block IPv4 traffic if some IPv6 node first requested it.<br />This applies to UDP, TCP and ICMP info (ping) packets. ICMP errors are not affected by this rule.
--dropInfo | Filtering of ICMPv6 info messages | Boolean | OFF | If you turn this on, pings (both requests and responses) will be blocked while being translated from ICMPv6 to ICMPv4.<br />For some reason, we're not supposed to block pings from ICMPv4 to ICMPv6, but since you need both a request and a response for a successful echo, the outcome seems to be the same.<br />This rule will not affect Error ICMP messages.
--dropTCP | Dropping externally initiated TCP connections | Boolean | OFF | Similar to `--dropAddr`, except it only affects TCP packets.
--toUDP | UDP session lifetime | Integer (seconds) | 5 minutes | When a UDP session has been lying around inactive for this long, its entry will be removed from the database automatically.
--toTCPest | TCP established session lifetime | Integer (seconds) | 2 hours | When an established TCP connection has remained inactive for this long, its existence will be questioned. Jool will send a probe packet to one of the endpoints and kill the session if a response is not received before the `--toTCPtrans` timeout.
--toTCPtrans | TCP transitory session lifetime | Integer (seconds) | 4 minutes | When a unhealthy TCP session has been lying around inactive for this long, its entry will be removed from the database automatically.<br />A "unhealthy" session is one in which the TCP handshake has not yet been completed, it is being terminated by the endpoints, or is technically established but has remained inactive for `--toTCPest` time.
--toICMP | ICMP session lifetime | Integer (seconds) | 1 minute | When a ICMP session has been lying around inactive for this long, its entry will be removed from the database automatically.

# --translate

Syntax:

	jool --translate <flag key> <new value>

Description:

These are several values that affect the way Jool behaves during the ["Translating the Packet" step](http://tools.ietf.org/html/rfc6146#section-3.7). This step happens while packets are being processed, and its purpose is to actually change their content (flipping protocols).

The following flag keys are available:

Flag | Name | Type | Default | Translation direction | Description
---- | ---- | ---- | ------- | ----------- | ---------
--setTC | Override IPv6 traffic class | Boolean | OFF | IPv4 to IPv6 | The [IPv6 header](http://en.wikipedia.org/wiki/IPv6_packet#Fixed_header)'s Traffic Class field is very similar to [IPv4](http://en.wikipedia.org/wiki/IPv4#Header)'s Type of Service (TOS).<br />If you leave this OFF, the TOS value will be copied directly to the Traffic Class field. If you turn this ON, Jool will always set Traffic Class as **zero** instead.
--setTOS | Override IPv4 type of service | Boolean | OFF | IPv6 to IPv4 | The [IPv6 header](http://en.wikipedia.org/wiki/IPv6_packet#Fixed_header)'s Traffic Class field is very similar to [IPv4](http://en.wikipedia.org/wiki/IPv4#Header)'s Type of Service (TOS).<br />If you leave this OFF, the Traffic Class value will be copied directly to the TOS field during IPv6-to-IPv4 translations. If you turn this ON, Jool will always set TOS as **--TOS** instead.
--TOS | IPv4 type of service | Integer | 0 | IPv6 to IPv4 | Value to set the TOS value of the packets' IPv4 fields during IPv6-to-IPv4 translations. _This only applies when `--setTOS` is ON; see above_.
--setDF | DF flag always on | Boolean | ON | IPv6 to IPv4 | If this is ON, Jool will always set the Don't Fragment flags (as 1).<br />If this is OFF, then Jool will set the DF flag only if the length of the IPv6 packet being translated is less or equal than 88 or higher than 1280 bytes. You do this to avoid black holes caused by ICMPv4 filtering or non-RFC2460-compatible IPv6 hosts.
--genID | Generate IPv4 identification | Boolean | OFF | IPv6 to IPv4 | All IPv4 packets contain an Identification field. IPv6 packets only contain an Identification field if they have a Fragment header.<br />If the incoming IPv6 packet has a fragment header, the [IPv4 header](http://en.wikipedia.org/wiki/IPv4#Header)'s Identification field is _always_ copied from the low-order bits of the IPv6 fragment header's Identification value.<br />Otherwise:<br />If `--genID` is OFF, the IPv4 header's Identification fields are set to zero.<br />If `--genID` is ON, the IPv4 headers' Identification fields are set randomly.
--boostMTU | Decrease MTU failure rate | Boolean | ON | IPv4 to IPv6 (ICMP errors only) | When a packet is too big for a link's MTU, routers generate [Packet too Big](http://tools.ietf.org/html/rfc4443#section-3.2) ICMP errors on IPv6 and [Fragmentation Needed](http://tools.ietf.org/html/rfc792) ICMP errors on IPv4. These error types are roughly equivalent, so Jool translates _Packet too Bigs_ into _Fragmentation Neededs_ and vice-versa.<br />These ICMP errors are supposed to contain the offending MTU so the emitter can resize and resend its packets accordingly.<br />The minimum MTU for IPv6 is 1280. The minimum MTU for IPv4 is 68. Therefore, Jool can find itself wanting to report an illegal MTU while translating a _Packet too Big_ into a _Fragmentation Needed_.<br />If `--boostMTU` is OFF, Jool will not attempt to fix MTU values of _Packet too Big_ ICMP errors when they are too small.<br />If `--boostMTU` is ON and an incoming _Fragmentation Needed_ reports a MTU which is smaller than 1280, Jool will report a MTU of 1280.<br />See [section 6 of RFC 6145](http://tools.ietf.org/html/rfc6145#section-6) if you need the rationale.
--plateaus | MTU plateaus | List of Integers separated by commas (If you want whitespace, remember to quote). | "65535, 32000, 17914, 8166, 4352, 2002, 1492, 1006, 508, 296, 68" | IPv4 to IPv6 (ICMP errors only) | See `--boostMTU` for a discussion on _Packet too Big_ and _Fragmentation Needed_.<br />The original ICMPv4 specification does not require IPv4 routers to report offending MTUs while responding _Fragmentation Needed_ errors, which means that some old hardware is bound to not set the field, which means that emitters will see zero MTUs.<br />In these cases, Jool will report as MTU the greatest plateau which is lower or equal than the incoming packet's Total Length field. Admittedly, this might or might not be the correct MTU, but is a very educated guess (See section 5 of [RFC 1191](http://tools.ietf.org/html/rfc1191) for the rationale).<br />Note that if `--boostMTU` is activated, the MTU will still be 1280 if the resulting plateau is less than 1280.<br />Also, you don't really need to sort the values while you input them. Just saying.
