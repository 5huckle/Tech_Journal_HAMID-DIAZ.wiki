1.
  a. 00-0C-29-12-2F-30
  b. 192.168.149.129
  c. 255.255.255.0
  d. 192.168.149.2
2. 192.168.1.33 - 192.168.1.62
3. 192.168.4.1 - 192.168.4.254

** ZENMAP

1. nmap -sn 192.168.149.1 - 192.168.149.254
2. SN specifies Ping scan
3. HOSTS: 2. ALIVE: 1. TIME: 8.07 seconds
3. nmap -T4 -F 192.168.149.1 - 192.168.149.254
4. t4 sets maximum range to scan. -f means fragment packets
5. HOSTS: 2. ALIVE: 1. TIME: 10.11 seconds
6. The quick scan clearly scans ports as well, which could take a little more time. 
7. nmap 192.168.149.1 - 192.168.149.254
8. HOSTS: 2. ALIVE: 1. TIME: 14.03 seconds
9. The quick scan was quicker than the regular scan. Both provide port information. I think the only difference is that if the network were larger, the regular scan would provide more comprehensive information about the network. 


1. -a didn't work. Literally the target and command wouldn't work together.
2. -v just means verbose, explaining what it is doing.
3. The new command didn't work and NMAP wouldn't scan. The previous scan only brought up one host, so by default it had the most ports open.
