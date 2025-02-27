* sudo nmap -Pn -n $IP -sC -sV -p- --open
* rustscan -a $box --ulimit 5000
* sudo nmap -Pn -n $box -sU --top-ports=100 --reason


#nmap -A $IP -Pn -oN tcp_scan.nmap   --> 
--> Running nmap with the -A and -Pn flags will perform an aggressive scan to detect OS details, running services, and open ports on the 	target IP address 192.168.247.156 while treating the target as if it is online, skipping the ICMP ping check.