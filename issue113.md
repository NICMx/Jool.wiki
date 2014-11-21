# Theorizing on [issue #113](https://github.com/NICMx/NAT64/issues/113)

It seems we need a communication protocol to get the redundant Jool instances in sync. conntrackd's code [seems a little scattered](http://conntrack-tools.netfilter.org/downloads.html), so I feel I need to think this through, to get an idea of what to expect.

So Jool Master (jm) keeps sending the BIB and session databases (there might be value in also sending the pools and the EAMT), perhaps whole (which sounds maybe more efficient CPU-wise), or perhaps in increments (which sounds more efficient bandwidth-wise):

![Fig.1 - Obvious setup](https://dl.dropboxusercontent.com/u/95836775/Jool2/113-1.svg)

Jool backup 1 (jb1) doesn't really need to know when jm falls. When that happens, it will have _a_ database and incoming packets will start appearing in its interfaces. Since the database [is being transferred via a different link](http://conntrack-tools.netfilter.org/manual.html#sync-requirements), and therefore jm might be still actually up (just unable to see new traffic), it seems there might be a period where jb1 is receiving the database and also packets... maybe jb1 should ignore traffic until the database is complete... (not sure on this one ATM)

When jm goes back up, it seems Keepalived returns control to jm. Seeing that jm is the dedicated/main NAT64, it is likely a more powerful computer, so Keepalived's decision makes sense. I'm not sure we can generalize this assumption and expect any control shifter to do the same, however.

Realizing upon activation that he is the master NAT64, jm will request the database to whichever backup currently has control... we need a special packet for that.

![Fig.2 - DB query](https://dl.dropboxusercontent.com/u/95836775/Jool2/113-2.svg)

I guess jm will have to ignore traffic until it has received the whole database? Otherwise conflicting mappings will probably be generated.

