DNS Enumeration:
DNS runs on port 53 udp/tcp

zone transfer: accessing a dns server's information
dig axfr dnsip
will often be protected against


Using a found dns server
nslookup can specify what dns server to use when performing a lookup, so you can use a dns server to identify other ip in a network 

#find ip using dns server specified
nslookup ipscan ipdns

nmap:
#skip host discovery
-Pn 

#make output grepable
-oG

#only open ports
--open


files made this week https://github.com/LilyFrench10/Ethical-Hacking/tree/main/week3 