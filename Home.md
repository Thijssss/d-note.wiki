These are my own notes which should help you setup your own system. I used Ubuntu 14.04 LTS.

`test`

Firewall:
`
# !/bin/bash
iptables -F
iptables -X
iptables -N LOGGING
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
iptables -A INPUT -i lo -j ACCEPT
 
# SSH Management
iptables -A INPUT -s 127.0.0.1/32 -d 0.0.0.0/0 -p tcp --dport 22 -i eth0 -j ACCEPT
 
# Anti Bruteforce
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --syn --dport 80 -m connlimit --connlimit-above 20 -j LOGGING
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --syn --dport 443 -m connlimit --connlimit-above 20 -j LOGGING
iptables -A LOGGING -m limit --limit 2/min -j LOG --log-prefix "iptables-http-connlimit: " --log-level 4
iptables -A LOGGING -p tcp -j REJECT --reject-with tcp-reset
 
# web Public Internet
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp ----dport 80 -i eth0 -j ACCEPT
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --dport 443 -i eth0 -j ACCEPT
 
# Reply op ICMP pings
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p icmp -j ACCEPT
 
# Allow established, related inkomende verbindingen
iptables -A INPUT -i eth0 -m state --state ESTABLISHED,RELATED -j ACCEPT
`
Required software:

`
apt-get install htop apache2 open-vm-tools ntp unzip python-flask python-crypto python-setuptools libapache2-mod-wsgi
`

