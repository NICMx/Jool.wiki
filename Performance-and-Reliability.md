## Performance and Reliability
When comparing two transition mechanisms, it has been observed that the performance of both of them is similar in general.  On ICMP Protocol, Jool v1.0 performs better than OpenBSD but, in UDP protocol, OpenBSD is clearly better, while in TCP protocol the performance difference is tight.  However, we must consider that Jool is inserted into the Operating System. The performance of Jool v1.0 can be improved if, instead of using standard libraries, specific functions are coded in order to solve some needed functionalities. 
The testing was done in normal performance computers; none of them were prepared in any special way. All the services were running as usual and the Operating System for the Client and Server computers is Linux with Ubuntu 12.04 LTS while the Operating System for the NAT64 is Linux with Ubuntu 12.04 LTS when testing with Jool v1.0 and Unix with OpenBSD 5.2 when testing with OpenBSD.
It is important to mention that the MTU (Maximum Transmission Unit) negotiated between the computers is 1,500 bytes. The ping testing was bounded by this specification.

### Network Configuration
Three computers were needed for the measurement stage: Client IPv6, Server IPv4 and Jool (NAT64); while two network configurations were set up: Client IPv4 – Server IPv4 and Client IPv6 – Jool – Server IPv4. Below both network configurations are shown.
 
![Figure 1](http://s18.postimg.org/ik7qzf0k9/image.png)
Figure 1. Network configuration showing Client IPv4 – Server IPv4

 ![Figure 2](http://s18.postimg.org/66uwsiavt/image.png)
Figure 2. Network configuration showing Client IPv6 – Jool (NAT64) – Server IPv4

The first network (Client IPv4 – Server IPv4) was set in order to achieve baseline data about the latency and throughput values as well as % memory and % CPU usage when Jool is not on the network. The second network (Client IPv6 – Jool – Server IPv4) was set to get latency and throughput values as well as % memory and % CPU usage when Jool is added on the network. At the end, the performance of the network with Jool is compared with the performance of the network without Jool knowing the overload due to the Jool element.

### Testing tools
* ICMP: Ping
* UDP: DNSperf
* TCP: Apache Bench

### Jool ICMP Performance
When the number of multi-users goes from 70 to 100, Jool shows an erratic performance (Figure 3), while OpenBSD having a similar performance seems to react in a smoother way. Considering this erratic performance, Jool has an increment in time of 11,852.17% in comparison with the baseline. Also an increment in time of 25.2% is observed when the number of queries changes (figure 4) and when the packet size changes the increment in time is of 25.5%, respect to the baseline.

![ICMP](http://s18.postimg.org/3qt3enst5/icmp.png)

### Jool UDP Performance
When testing UDP protocol, it was observed that both transition mechanisms had problems getting reliable information. When changing the client numbers, OpenBSD shows an increment of 21%, respect to the baseline and Jool v1.0 shows an increment of 104.5% (Figure 6). Also an increment of 156.6% is observed when the number of queries changes. (Figure 7)

![UDP](http://s18.postimg.org/o20cn7vrt/udp.png) 

### Jool TCP Performance
When the number of multi-users goes from 70 to 100, Jool shows an increment of 8.02% in the time required to process a petition (Figure 8).  Also an increment in time of 21.85% is observed when the number of queries changes (figure 10) and when the packet size changes, it describes a linear relationship with an increase of only 3.8% compared to baseline (Figure 12).

 ![TCP](http://s18.postimg.org/avawnp02h/tcp.png) 
