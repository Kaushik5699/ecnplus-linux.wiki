# ECN+ TCP Linux Page.
***
**Introduction**

**_ECN+_** is an improvement over the traditional existing **_ECN (Explicit Congestion Notification)_**, which is a congestion control mechanism that is used to notify the sender about a network congestion or overflow. This original version of ECN was proposed in **_RFC 3168_** and it has been implemented in the mainline of **_Linux kernel_**.

**Working of the original ECN**

In the **_TCP/IP_** stack, congestion is usually detected by loss of packets during transmission. But with ECN the congestion is detected with the help of header bits that are sent along with the data and are echoed back by the receiver in the acknowledgment packets. The receiver echoes back the acknowledgement packets with certain bits of the header set to indicate that a congestion has been encountered.<br>
ECN is an optional feature that may be used between two ECN-enabled endpoints when the underlying network infrastructure also supports it.<br>
ECN Negotiation happens when establishing a connection. After ECN is negotiated, a router which is ECN aware may set certain bits in the IP header to indicate impending congestion. The receiver of this packet echoes this information back to the sender who can reduce its transmission rate.

**TCP/IP Header**

![](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwi4z_ay6YreAhXyoIsKHZxSBiMQjRx6BAgBEAU&url=https%3A%2F%2Fstackoverflow.com%2Fquestions%2F24480272%2Fwhere-is-the-source-and-destination-address-fields-in-tcp-header&psig=AOvVaw0S-4d_uSffJLfa2yEpIoZc&ust=1539774561248728)



