## LAB 1
1. 
<pre>

C:\Users\jibreel.hamiddiaz>nslookup www.champlain.edu
Server:  UnKnown
Address:  192.168.149.2

Non-authoritative answer:
Name:    www.champlain.edu
Address:  208.115.107.132**


</pre>

<pre>
C:\Users\jibreel.hamiddiaz>ping 208.115.107.132

Pinging 208.115.107.132 with 32 bytes of data:
Reply from 208.115.107.132: bytes=32 time=65ms TTL=128
Reply from 208.115.107.132: bytes=32 time=65ms TTL=128
Reply from 208.115.107.132: bytes=32 time=66ms TTL=128
Reply from 208.115.107.132: bytes=32 time=66ms TTL=128

Ping statistics for 208.115.107.132:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 65ms, Maximum = 66ms, Average = 65ms
</pre>

<pre>
C:\Users\jibreel.hamiddiaz>tracert -d www.champlain.edu

Tracing route to www.champlain.edu [208.115.107.132]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.149.2
  2     1 ms     1 ms    <1 ms  192.168.1.250
  3     2 ms     2 ms     1 ms  192.168.9.251
  4    <1 ms    <1 ms    <1 ms  10.0.0.111
  5     1 ms     1 ms     1 ms  10.0.2.2
  6     2 ms     2 ms     1 ms  204.13.40.101
  7     7 ms    13 ms     5 ms  204.13.47.113
  8     1 ms     1 ms     1 ms  10.10.129.77
  9     8 ms     8 ms     7 ms  216.66.24.137
 10     9 ms     9 ms     9 ms  184.105.213.217
 11    26 ms    26 ms    26 ms  184.105.223.161
 12    32 ms    32 ms    33 ms  184.105.223.178
 13    81 ms    65 ms    66 ms  184.104.194.21
 14    67 ms    67 ms    67 ms  206.81.80.37
 15    67 ms    68 ms    70 ms  216.244.88.166
 16    68 ms    89 ms    74 ms  216.244.88.10
 17    71 ms    65 ms    67 ms  216.176.176.116
 18    65 ms    65 ms    67 ms  208.115.107.132

Trace complete.

</pre>

I did not see a question 5