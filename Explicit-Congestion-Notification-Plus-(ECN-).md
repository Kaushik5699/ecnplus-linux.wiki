# ECN+ TCP Linux Page.
***
**Introduction**

**_ECN+_** is an improvement over the traditional existing **_ECN (Explicit Congestion Notification)_**, which is a congestion control mechanism that is used to notify the sender about a network congestion or overflow. This original version of ECN was proposed in **_RFC 3168_** and it has been implemented in the mainline of **_Linux kernel_**.

**Working of the original ECN**

In the **_TCP/IP_** stack, congestion is usually detected by loss of packets during transmission. But with ECN the congestion is detected with the help of header bits that are sent along with the data and are echoed back by the receiver in the acknowledgment packets. The receiver echoes back the acknowledgement packets with certain bits of the header set to indicate that a congestion has been encountered.<br>
ECN is an optional feature that may be used between two ECN-enabled endpoints when the underlying network infrastructure also supports it. ECN allows end to end notification _without dropping packets_<br>
ECN Negotiation happens when establishing a connection. After ECN is negotiated, a router which is ECN aware may set certain bits in the IP header to indicate impending congestion. The receiver of this packet echoes this information back to the sender who can reduce its transmission rate.

**TCP/IP Header**

* The initial TCP SYN packet handshake includes the addition of *_ECN-echo capability_* and *_Congestion Window Reduced (CWR)_* flags to allow the sender or the receiver to negotiate between each other regarding any congestion.
* These two flags represent the occurrence of congestion in network and warn the peers by setting to these flags in the IP header to certain value.
![](https://github.com/Kaushik5699/ecnplus-linux/blob/ecnplus-linux/tcp_header.jpg)

