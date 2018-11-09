# ECN+ TCP Linux Page.

**Introduction**

***

**_ECN+_** is an improvement over the traditional existing **_ECN (Explicit Congestion Notification)_**, which is a congestion control mechanism that is used to notify the sender about a network congestion or overflow. This original version of ECN was proposed in **_RFC 3168_** and it has been implemented in the mainline of **_Linux kernel_**.

**Working of the original ECN**

***

In the **_TCP/IP_** stack, congestion is usually detected by loss of packets during transmission. But with ECN the congestion is detected with the help of header bits that are sent along with the data and are echoed back by the receiver in the acknowledgment packets. The receiver echoes back the acknowledgement packets with certain bits of the header set to indicate that a congestion has been encountered.<br>
ECN is an optional feature that may be used between two ECN-enabled endpoints when the underlying network infrastructure also supports it. ECN allows end to end notification _without dropping packets_<br>
ECN Negotiation happens when establishing a connection. After ECN is negotiated, a router which is ECN aware may set certain bits in the IP header to indicate impending congestion. The receiver of this packet echoes this information back to the sender who can reduce its transmission rate.

A typical sequence of events when using ECN is mentioned below:

* An ECT codepoint is set in packets transmitted by the sender to indicate that ECN is supported by the transport entities for these packets.

* An ECN-capable router detects impending congestion and detects that an ECT codepoint is set in the packet it is about to drop. Instead of dropping the packet, the router chooses to set the CE codepoint in the IP header and forwards the packet.

* The receiver receives the packet with the CE codepoint set, and sets the ECN-Echo flag in its next TCP ACK sent to the sender.

* The sender receives the TCP ACK with ECN-Echo set, and reacts to the congestion as if a packet had been dropped.

* The sender sets the CWR flag in the TCP header of the next packet sent to the receiver to acknowledge its receipt of and reaction to the ECN-Echo flag.

[Source](https://tools.ietf.org/html/rfc3168#page-12)

**TCP/IP Header**

***
* The initial TCP SYN packet handshake includes the addition of *_ECN-echo capability_* and *_Congestion Window Reduced (CWR)_* flags to allow the sender or the receiver to negotiate between each other regarding any congestion.<br>
* These two flags represent the occurrence of congestion in network and warn the peers by setting to these flags in the IP header to certain value.<br>
* The sender sets the ECN Capable Transport (ECT) bit in all packets sent.<br>
* If the sender receives a TCP packet with the ECN-echo flag set in the TCP header, the sender will adjust its congestion window, as if it had undergone fast recovery from a single lost packet.<br>
* The next sent packet will set the TCP CWR flag, to indicate to the receiver that it has reacted to the congestion. The additional caveat is that the sender will react in this way at most once every RTT interval. Further, TCP packets with the ECN-echo flag set will have no further effect on the sender within the same RTT interval.<br> 
* The receiver will set the ECN-echo flag in all packets, when it receives a packet with the CE bit set. This will continue until it receives a packet with the CWR bit set, indicating that the sender has reacted to the congestion. The ECT flag is set only in packets that contain a data payload. TCP ACK packets that contain no data payload should be sent with the ECT bit clear.
[Source](https://en.wikipedia.org/wiki/Explicit_Congestion_Notification) 
![](https://github.com/Kaushik5699/ecnplus-linux/blob/ecnplus-linux/tcp_header.jpg)
[Source](https://stackoverflow.com/questions/24480272/where-is-the-source-and-destination-address-fields-in-tcp-header)<p align="center">Above is the representation of the TCP Header along with the flags.</p>
<p align="center">
<!--[alt text](http://1.bp.blogspot.com/-tfuhIb-blCE/T5QidPZHTgI/AAAAAAAAEoQ/s5Prfka2gZ4/s1600/a.jpg "IP header")-->
<img src = "http://1.bp.blogspot.com/-tfuhIb-blCE/T5QidPZHTgI/AAAAAAAAEoQ/s5Prfka2gZ4/s1600/a.jpg" alt="IP Header"><br><br>
IP Header
</p>

***

Example:
<br>
* Host A is sending TCP data to host B. <br>
* Host A sends Segments 1 through 5. <br>
* Segment 2 is forwarded by an ECN-capable router that is experiencing congestion, which sets the ECN field in the IP    header to 11. <br>
* When Host B receives this segment, it sends ACKs with the ECE flag set. <br>
* When Host A receives the first ACK with the ECE flag set, it lowers its transmission rate and sends its next segment (Segment 6) with the CWR flag set. <br>
* Upon receipt of Segment 6 with the CWR flag set, Host B sends subsequent ACKs with the ECE flag cleared.<br>

**Developments on existing ECN**

***
_ECN+_

ECN+ is a development over the conventional ECN the header bits that are used for notification of congestion in data packets are also used by SYN/ACK packets for the same.
<br>
```
/* Packet ECN state for a SYN.  */
static void tcp_ecn_send_synack(struct sock *sk, struct sk_buff *skb)
{
	const struct tcp_sock *tp = tcp_sk(sk);

	TCP_SKB_CB(skb)->tcp_flags &= ~TCPHDR_CWR;
	if (!(tp->ecn_flags & TCP_ECN_OK))
		TCP_SKB_CB(skb)->tcp_flags &= ~TCPHDR_ECE;
	else if (tcp_ca_needs_ecn(sk) ||
		 tcp_bpf_ca_needs_ecn(sk))
		INET_ECN_xmit(sk);
}
```
The above is the existing code for the output TCP SYN packet in the file **_/linux/net/ipv4/tcp_output.c_**. Though this code can be used as it is for ECN there is no functionality added in it. In this project we take these code snippets and add functionality such that ECN header bits are also used by SYN and ACK packets.
The key point here is that ECN is available for all the packets in TCP. As we know the difference between a SYN/ACK packet from a data packet is the SYN/ACK bit of the TCP header.
```
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef _INET_ECN_H_
#define _INET_ECN_H_

#include <linux/ip.h>
#include <linux/skbuff.h>

#include <net/inet_sock.h>
#include <net/dsfield.h>

enum {
	INET_ECN_NOT_ECT = 0,
	INET_ECN_ECT_1 = 1,
	INET_ECN_ECT_0 = 2,
	INET_ECN_CE = 3,
	INET_ECN_MASK = 3,
};
```
The above code snippet is from **_/include/net/inet_ecn.h_** and this defines how the classic ecn functions as wrt. the available codes for congested and non-congested routes. This above snippet underlies all the available code in files like tcp_output.c, tcp_input.c just to name a few as these classes use the same code for defining the response and ack from sender and vice versa. Here skbuff header is nothing but the socket buffer that contains the classes to handle packets.