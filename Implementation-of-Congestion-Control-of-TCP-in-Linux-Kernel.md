The main files that deal with the TCP code in the kernel are listed here. Many of these files could be found under net/ipv4/ directory in the Linux kernel code, unless it is mentioned otherwise.

*  **tcp.h:** TCP related definitions are included in this file, including the data structures defined above. This file exist both in include/net/ and include/linux/ directories.
*  **tcp.c:** includes general TCP code and covers the interface between different sockets and the rest of the TCP code.
*  **tcp_input.c:** This file contains information about incoming packets and also the recovery state machine.
*  **tcp_output.c:** This file concerns with sending packets into the network. It contains some of the functions that are called from the congestion control framework.
*  **tcp_ipv4.c:** IPv4 TCP specific code. This function hands the relevant packets to the congestion control framework. 
* **tcp_timer.c:** Timer management functions.
* **tcp_cong.c:** Implements pluggable TCP congestion control support and congestion control’s core framework with default implementation of New Reno logic.
* **tcp_[name of algorithm].c:** These files implement all the different congestion control algorithms. For exam- ple, tcp_vegas.c implements the Vegas logic and tcp_cubic.c implements the TCP Cubic.

***