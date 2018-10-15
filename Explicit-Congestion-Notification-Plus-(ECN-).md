# ECN+ TCP Linux Page.
***
**Introduction**

**_ECN+_** is an improvement over the traditional existing **_ECN (Explicit Congestion Notification)_**, which is a congestion control mechanism that is used to notify the sender about a network congestion or overflow. This original version of ECN was proposed in **_RFC 3168_** and it has been implemented in the mainline of **_Linux kernel_**.

**Working of the original ECN**

In the **_TCP/IP_** stack, the congestion is usually detected by loss of packets during transmission but with ECN the congestion is detected with the help of header bits that are sent along with the data and are echoed back by the receiver in the acknowledgment packets. The receiver echoes back the acknowledgement packets with certain bits of the header set to indicate that a congestion has been encountered.

**TCP/IP Header**




