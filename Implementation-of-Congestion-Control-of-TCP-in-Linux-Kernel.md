##  Implementation of Congestion control of TCP in Linux Kernel


The main files that deal with the TCP code in the kernel are listed here. Many of these files could be found under net/ipv4/ directory in the Linux kernel code, unless it is mentioned otherwise.

**tcp.h:** TCP related definitions are included in this file, including the data structures defined above. This file exist both in include/net/ and include/linux/ directories.
<br>
**tcp.c:** includes general TCP code and covers the interface between different sockets and the rest of the TCP code .
***