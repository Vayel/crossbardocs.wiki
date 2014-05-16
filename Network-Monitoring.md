```
sudo netstat -nlpt

ss -tni | grep 8080

sudo iptables -L

sudo iptables -A INPUT -p tcp --dport 8080
sudo iptables -A INPUT -p tcp --sport 8080

sudo iptables -A INPUT -p tcp --dport 8080
sudo iptables -A OUTPUT -p tcp --dport 8080

sudo iptables -L -vxn

sudo iftop -nNP
```