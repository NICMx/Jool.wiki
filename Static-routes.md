A basic NAT64 installation will give your IPv6 network access to your average IPv4 Internet, but it's a little or very annoying that IPv4 nodes cannot talk to IPv6 ones without the latter having started the conversations.

But NAT64 does inherit from NAT the ability to configure manual bindings between inner and outer nodes, so if you want to say, publish a server on your IPv6 network for the entire world to see, read on.

Keep in mind that you do not usually publish your entire network because you'd need as many IPv4 addresses as you do IPv6 ones, which sorely defeats most of the purpose of being behind a NAT machine. You usually use static bindings to publish specific services on specific ports on specific servers.

![Network design](https://dl.dropboxusercontent.com/u/95836775/Jool/Static-network.svg)

So what we have here is, the IPv6 nodes can see a HTTP server by querying 1::1 on port 80. What we want is to make it available to the outside via the 1.2.3.4 address on port 5678 (We'll use a different port just because we can).

You cannot tell the NAT64 the static bindings during module insertion because that'd be very cumbersome, so we devised a userspace client for you to talk to Jool with. You need to install a little framework first, though:

```bash
$ sudo apt-get install libnl-3-dev
```

Now compile the userspace application like so:

```bash
NAT64-master$ cd usr
NAT64-master/usr$ make
```

Now to actually create the mapping, you have to run something in the lines of this:

```bash
NAT64-master/usr$ ./jool --bib --add <protocols> --bib6=<Ipv6 address>#<"IPv6" port> --bib4=<IPv4 address>#<"IPv4" port>
```

which in our example will translate into:

```bash
NAT64-master/usr$ ./jool --bib --add --tcp --bib6=1::5#80 --bib4=1.2.3.4#5678
```

***

If it throws you an error, run `dmesg` to know the cause. Most likely you're using a IPv4 address you didn't add to the pool. You can remove the module and re-insert it using the correct parameter, but since you now know the userspace application you can just type

```bash
NAT64-master/usr$ ./jool --pool4 --add --address=1.2.3.4
```

Then retry the insertion of the mapping.

***

And have fun.

![Test](https://dl.dropboxusercontent.com/u/95836775/Jool/Static-hiya.png)

Yes, the command is a little redundant. You can abbreviate it if you want:

```bash
NAT64-master/usr$ ./jool -bat --bib6=1::5#80 --bib4=1.2.3.4#5678
```

If you need to remove the binding, replace "add" for "remove" and specify either side of the equation (Mappings are unique on both sides):

```bash
NAT64-master/usr$ ./jool --bib --remove --tcp --bib6=1::5#80
or
NAT64-master/usr$ ./jool --bib --remove --tcp --bib4=1.2.3.4#5678
or
NAT64-master/usr$ ./jool -brt --bib6=1::5#80
or
NAT64-master/usr$ ./jool -brt --bib4=1.2.3.4#5678
```

Suggestions? aleiva@nic.mx and/or https://github.com/NICMx/NAT64/issues.