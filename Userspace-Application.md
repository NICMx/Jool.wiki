-- WIP

This is what you can do with the userspace application under the [usr/](https://github.com/NICMx/NAT64/tree/master/usr) folder. See [Static Routes](https://github.com/NICMx/NAT64/wiki/Static-routes) for an intro.

# --pool6

Syntax:

	jool --pool6 [<operation>] [--prefix <prefix>]

Arguments:

	<operation> := --display | --add | --remove
	<prefix> := <prefix address>/<prefix length>

Description:

Interacts with Jool's IPv6 pool. The pool dictates which packets coming from the IPv6 side are processed; if an incoming packet's destination address has one of the IPv6 prefixes, the packet is translated. Otherwise it is handed to the kernel to either be forwarded in some other way or handed to the upper layers.

About the operations:

* Using `--display`, the application prints Jool's current prefixes. The `--prefix` parameter is ignored. This is the default operation.
* Using `--add`, Jool adds the `--prefix` prefix to the pool.
* Using `--remove`, Jool deletes the `--prefix` prefix from the pool.

Examples:
```bash
# Display the current prefixes.
./jool --pool6
# Remove the default prefix.
./jool --pool6 --remove --prefix 64:ff9b::/96
# Return the default prefix.
./jool --pool6 --add --prefix 64:ff9b::/96
```

# --pool4

# --bib

# --session

# --filtering

Syntax:

	jool --filtering <flag key> <new value>

Description:

These are several values that affect the way Jool behaves during the ["Filtering and Updating" step](http://tools.ietf.org/html/rfc6146#section-3.5). This step happens while packets are being processed, and its purpose is to _drop_ packets on certain circumstances and _update_ the database so future packets can be identified.

The following flag keys are available:

Address-dependent filtering  
Flag: --dropAddr  
Type: Boolean  
Default: OFF  
Description: 

Filtering of ICMPv6 info messages  
Flag: --dropInfo  
Type: Boolean  
Default: OFF  
Description:

Dropping externally initiated TCP connections  
Flag: --dropTCP  
Type: Boolean  
Default: OFF  
Description:

UDP session lifetime  
Flag: --toUDP  
Type: Integer (seconds)  
Default: 5 minutes  
Description:

TCP established session lifetime  
Flag: --toTCPest  
Type: Integer (seconds)  
Default: 2 hours  
Description:

TCP transitory session lifetime  
Flag: --toTCPtrans  
Type: Integer (seconds)  
Default: 4 minutes  
Description:

ICMP session lifetime  
Flag: --toICMP  
Type: Integer (seconds)  
Default: 1 minute  
Description:

# --translate

Syntax:

	jool --translate <flag key> <new value>

Description:

These are several values that affect the way Jool behaves during the ["Translating the Packet" step](http://tools.ietf.org/html/rfc6146#section-3.7). This step happens while packets are being processed, and its purpose is to actually change their content (flipping protocols).

The following flag keys are available:

Name: Override IPv6 traffic class  
Flag: --setTC  
Type: Boolean  
Default: OFF  
Description:

Name: Override IPv4 type of service  
Flag: --setTOS  
Type: Boolean  
Default: OFF  
Description:

Name: IPv4 type of service  
Flag: --TOS  
Type: Integer  
Default: 0  
Description:

Name: DF flag always on  
Flag: --setDF  
Type: Boolean  
Default: ON  
Description:

Name: Generate IPv4 identification  
Flag: --genID  
Type: Boolean  
Default: OFF  
Description:

Name: Decrease MTU failure rate  
Flag: --boostMTU  
Type: Boolean  
Default: ON  
Description:

Name: MTU plateaus  
Flag: --plateaus  
Type: List of Integers separated by commas (If you need whitespace, remember to quote).  
Default: "65535, 32000, 17914, 8166, 4352, 2002, 1492, 1006, 508, 296, 68"  
Description:

Name: Packet reserved head room  
Flag: --head  
Type: Integer (bytes)  
Default: 0  
Description:

Name: Packet reserved tail room  
Flag: --tail  
Type: Integer (bytes)  
Default: 0  
Description: