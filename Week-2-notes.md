host discovery using ping,fping, and nmap

ping/fping loop in bash

#!/bin/bash

> sweep.txt

for i in {2..50}; do
    
    if ping -c 1 -W 1 10.0.5.$i >/dev/null 2>&1; then
        echo 10.0.5.$i >> sweep.txt
    fi
done
#this pings each of of the ips in range, and if the pings succeed adds them to the text file
# >/dev/null redirects the standard output of the ping , which is the 64 bytes from 10.0.5.3: icmp_seq=1 ttl=64 time=0.3 ms
$2>&1 redirects the standard error
#for fping replace the if line with "if fping -c1 -t1000 "$IP" >/dev/null 2>&1; then"
#make sure to give permissions to the bash files to run them



nmap one liner: scans ips in a range and exports them to a text file
nmap -sn -n 10.0.5.2-50 | awk '/Nmap scan report for/{print $NF}' > sweep3.txt

#the awk find the line in the quotes and prints $NF, which is the last part of that found line, to the text file. an example line it reads from nmap is "Nmap scan report for 10.0.5.2" so the last part of the line is the ip 10.0.5.2 during a successful request.


xfreerdp3 /u:your_user /p:your_pass /v:ipaddressexample



