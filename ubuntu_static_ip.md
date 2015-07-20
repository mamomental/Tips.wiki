```
sudo vi /etc/network/interfaces
```
  
    auto eth0 
    iface eth0 inet static 
    address 192.168.0.100 
    netmask 255.255.255.0 
    netwrok 192.168.0.0 
    broadcast 192.168.0.255 
    gateway 192.168.0.1 
    mtu 9014 
    dns-nameservers 168.126.63.1 
    # nameserver를 지정하지 않으면 apt-get 에서 에러가 발생한다. 
  
```
sudo /etc/init.d/networking restart
```