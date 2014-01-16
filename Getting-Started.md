This is a tutorial on how get Jool installed and running from scratch. Its main focuses are compilation and installation, but at the end it will also probe the system in a nonsensical and over-simplified setup so you can see the software running as quickly as possible (for a tutorial actually focused on deployment, see [the second tutorial](https://github.com/NICMx/NAT64/wiki/NAT64-Pools)).

The tutorial is intended for newcomers; I will assume that you know what an IP address is, how to open a terminal, change directories, get permissions, and not much more. Being acquainted with NAT helps but it's not a requirement. If you don't need this much theory, maybe you just want to skip to the project's [INSTALL](https://github.com/NICMx/NAT64/blob/master/INSTALL) file instead (which is sort of a summary of this).

# Background

Here's the deal:

Say you want to upgrade your network to IPv6 and you still want access to the IPv4 Internet.
Your situation will probably look like this:

![Initial state](https://dl.dropboxusercontent.com/u/95836775/Jool/1.png)

I'm going to over-simplify this, and assume your network and the Internet are a single computer each (hence ignoring routers). Also, for the first half of the thing we'll leave the DNS out of the equation. We will also configure addresses manually, since DHCP is not affected by NAT64:

![Simplified initial state](https://dl.dropboxusercontent.com/u/95836775/Jool/2.png)

This will also minimize your pain if you're just becoming acquainted with Jool, since you will only need three boxes, all of which can be simple personal computers.

In order to deploy Jool, you want to throw in a Linux machine:

![Dual-stack Linux in between.](https://dl.dropboxusercontent.com/u/95836775/Jool/3.png)

This computer needs to fulfill the following requirements:

* Kernel version 2.6.38 to 3.9.2. Higher versions are probably fine, but we haven't tested them.

```bash
$ uname -r
```

![uname - Sample](https://dl.dropboxusercontent.com/u/95836775/Jool/Linux-uname.png)

-------------

Warning: It has been pointed out to us that the module should not be inserted to a 3.1.2 kernel. Sorry, we're still figuring it out (https://github.com/NICMx/NAT64/issues/72).

-------------

* Have at least two interfaces (One for IPv4, one for IPv6).

```bash
$ ifconfig
```

![Ifconfig - sample](https://dl.dropboxusercontent.com/u/95836775/Jool/Linux-ifconfig.png)

# Compilation and Installation

I can't provide binaries for you to download. Because they depend on architecture, kernel version and maybe other stuff, you will have to compile the source, which means you need a few tools.
And sorry; we don't have a configure script yet, but here's a walkthrough.

----------

Important note for git users: We no longer use the code's master branch for potentially destructive development. https://github.com/NICMx/NAT64 should _always_ contain the latest stable version, at least until we manage to publish the official website. Even if the git repository has tags, you should stick to the latest commit of the master branch if you want to play safe.

----------

You need:
* Jool. Either press the "Download ZIP" button at https://github.com/NICMx/NAT64 or (if you use git) run `git clone git@github.com:NICMx/NAT64.git`.
* unzip (just to extract Jool, if you used the download button above).
	- Most distros feature it by default.
* gcc and make. This is distro-specific. Here's a few pointers, depending on your packaging tool:
	- Apt-get (Debian): `$ apt-get install build-essential`
	- Pacman (Arch Linux): `$ pacman -S base-devel`
	- Zypper (OpenSUSE): `$ zypper install gcc make`
	- If you're using Ubuntu or CentOS, you should already have them.
* Your kernel headers (Any kernel module depends on these):
	- Apt-get (Debian, Ubuntu): `$ apt-get install linux-headers-$(uname -r)`
	- Pacman (Arch Linux): `$ pacman -S base-devel` (Right, you don't have to do it again.)
	- If you're using CentOS: `$ apt-get install linux-headers-$(uname -r)`
	- Zypper (OpenSUSE): `$ zypper install kernel-source`
* (And just to make sure Jool works as expected) ethtool
	- Apt-get: `$ apt-get install ethtool`
	- Pacman: `$ pacman -S ethtool`
	- Zypper: `$ zypper install ethtool`

Now compile it:

```bash
$ unzip NAT64-master.zip # omit this one if you downloaded via git, of course.
$ cd NAT64-master/mod
NAT64-master/mod$ make
```

Then copy the binaries to your system's module pool:

```bash
NAT64-master/mod$ make modules_install
```

And finally make your system aware of the new module:

```bash
NAT64-master/mod$ depmod
```

Well, the binaries are ready, but before running them you want to configure your everything a little:

# Configuration

For the rest of the tutorial, I will assume the following setup:

![Planned addresses](https://dl.dropboxusercontent.com/u/95836775/Jool/4.png)

(Do not mind the outer OSs; the variety just means you can put there whatever you want.)

I probably don't need to tell you how to configure your network manually, but here is one way for each of the operative systems pictured above:

* Configure node B

```bash
# Turn off the network manager because we're badass like that.
sudo stop network-manager
# Configure the cord.
sudo ifconfig eth0 inet6 add fd13:54a9:078e:3c16::1/64
# Create a wireless network so Node A can find us
# (Note, we only have to do this because we chose to use a wireless interface, see the diagram).
sudo iwconfig wlan0 mode Ad-hoc essid jool
# Configure the air.
sudo ifconfig wlan0 192.168.0.2 netmask 255.255.255.0 up
```

* Configure node A

Apple menu > System Preferences > Network. Open the Wi-Fi configuration, open the "Network Name" menu and find the "jool" Network we created on Node B:

![Manual wireless on Mac](https://dl.dropboxusercontent.com/u/95836775/Jool/Mac-config1.png)

Then press the "Advanced..." button and fill in using the design above:

![Manual addresses on Mac](https://dl.dropboxusercontent.com/u/95836775/Jool/Mac-config2.png)

Press "OK", press "Apply", close.

* Configure node C

Open the Local Network Adapter settings, turn IPv6 on and IPv4 off:

![IPv6 on Windows](https://dl.dropboxusercontent.com/u/95836775/Jool/Windows-config1.png)

Then open the Ipv6 Protocol Version 6 (TCP/IP) Properties:

![Manual addresses on Windows](https://dl.dropboxusercontent.com/u/95836775/Jool/Windows-config2.png)

Note that nodes A and C still have no way to interact with each other. Before we allow them to, make sure you're on the right track:

![Pings from node A](https://dl.dropboxusercontent.com/u/95836775/Jool/Mac-pings.png)

![Pings from node C](https://dl.dropboxusercontent.com/u/95836775/Jool/Windows-pings.png)

![Pings from node B](https://dl.dropboxusercontent.com/u/95836775/Jool/Linux-pings.png)

The network is out of the way now, so let's get cracking with Jool:

First, turn node B into a router. In and of itself, NAT64 is just the packet translation mechanism; everything routing-related is taken from Linux's existing functionality. So if node B needs to know where it should be forwarding stuff, enable it:

```bash
$ sudo sysctl -w net.ipv4.conf.all.forwarding=1
$ sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

We've come to realize enabling forwarding does not get you rid of [offloading](http://en.wikipedia.org/wiki/Large_receive_offload). Though it does add too much functionality to routers for comfort, offloading is particularly hazardous in a IPv6-featuring environment since IPv6 routers are not expected to reassemble or create fragments (more details [here](https://github.com/NICMx/NAT64/wiki/The-problem-with-Offloading)). If your kernel supports it, the following command will massively improve performance.

```bash
$ sudo ethtool --offload eth0 tso off ufo off gso off gro off lro off
$ sudo ethtool --offload wlan0 tso off ufo off gso off gro off lro off
```
(If it complains it cannot change something, keep in mind it can already be off; run `sudo ethtool --show-offload [interface]` to figure it out.)

Finally, the RFC demands us to get rid of martian packets (even if it didn't, it's still a good idea). We didn't include it in Jool itself since it comes, often by default, in Linux itself.

```bash
$ sudo sysctl -w net.ipv4.conf.all.log_martians=1
(TODO hey, that looks like it only applies to IPv4)
```

And we're done. The following command will stick Jool to your Kernel. It uses by default addresses 192.168.2.1 through 192.168.2.4 as its IPv4 pool, and prefix 64:ff9b::/96 as its IPv6 pool (more on this later).

```bash
$ modprobe jool
```

You know you've done everything correctly if you can ping node A from node C using the prefix + node A's address as the target IPv6 address (You _cannot_ contact C from A unless you create [static bindings](https://github.com/NICMx/NAT64/wiki/Static-bindings)).

![Translated pings](https://dl.dropboxusercontent.com/u/95836775/Jool/Windows-ICMP.png)

If you know your network sniffing, you can see packets being translated on node B:

![Wireshark output](https://dl.dropboxusercontent.com/u/95836775/Jool/Linux-Ws.png)

If you publish a server on node A, you can see it from C as well:

![Translated HTTP messages](https://dl.dropboxusercontent.com/u/95836775/Jool/Windows-TCP.png)

# Explanation

So what is going on?

1. Node C creates a packet for someone called "64:ff9b::192.168.0.1". It can tell it doesn't belong to its own network, so the packet is sent to its default gateway, node B.
2. Node B then realizes the destination address contains the NAT64 prefix so Jool gets to process it. Among several modifications it does to the layer 3 and layer 4 headers, it strips the prefix from the destination and sets one from its own pool as the source. The result is a packet that goes to 192.168.0.1 from (say) 192.168.2.1.
3. Completely unaware of the translation, node C answers what it perceives as your average IPv4 packet. Thus a response from 192.168.0.1 to 192.168.2.1 is born.
4. Node B again realizes that the destination address belongs to one of its pools, so before any routing happens Jool gets to meddle with the packet.
Jool _remembers_ that C previously wrote to someone who ended up being 192.168.0.1, so it infers the new packet is the response to that. As such, it forwards the data to C.
5. Again completely unaware of the translation, node C receives the answer as if nothing weird just happened.

You might realize that all of this is possible because "192.168.0.1" is encoded inside of "64:ff9b::192.168.0.1". This being the case, you can also draw the conclusion that node A cannot be the one who starts the communication, since "64:ff9b::192.168.0.1" cannot be encoded inside of "192.168.0.1" and also Jool wouln't be able to _remember_ a mapping of addresses that never happened.

And then you might want to realize that I just explained NAT to you, except with IPv6 in one side of the equation. Hence "NAT-six-four".

See the [next tutorial](https://github.com/NICMx/NAT64/wiki/NAT64-Pools) for further insight.

# DNS

TODO