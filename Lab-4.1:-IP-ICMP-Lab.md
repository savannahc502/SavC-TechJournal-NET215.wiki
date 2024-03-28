Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# Lab 4-1: IP/ICMP Lab

This lab used Wireshark capture to analyze ICMP packets, namely ICMP packets sent as a part of the traceroute command. 

### Relationship Between ICMP, TraceRoute, and TTL

The traceroute command uses the Time-To-Live (TTL) of ICMP packets to determine the IP addresses of the hops along the path to the destination. Traceroute sends out multiple ICMP packets, all with increasing TTL values. TTL values are counted by hops -- so, when an ICMP packet reaches a router, it's TTL is decreased by one. If a router receives an ICMP packet with a TTL of 1, the TTL goes down to 0 and a TTL Exceeded message is sent back to the original sending device (the device that initiated the traceroute).


The TTL Exceeded message holds the IP address of the sender. So, with each TTL Exceeded message, the traceroute device is able to record the IP address of that hop, and thus is able to build a path of hops to the ultimate destination.


Reference: https://obkio.com/blog/traceroutes-what-are-they-and-how-do-they-work/
