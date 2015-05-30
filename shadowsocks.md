
***  
**> install on Ubuntu (server&client)**  

_cmd to install the ss server/client in python version._  

    sudo apt-get install pip
    sudo pip install shadowsocks
    sudo pip install -U shadowsocks  //update ss   

_config format for server/client._  

    /etc/ss.cfg:  
    {  
     "server":"xx.xx.xx.xx",  
     "server_port":xx,  
     "local_port":xx,    //only needs in client use
     "password":"xxxxx",  
     "method":"aes-256-cfb",  
    } 
  
_use **supervisor** to auto start **ssserver** on host server._  

    supervisord.conf:
    [program:shadowsocks]
    command=ssserver -c /etc/ss.cfg
    autostart=true
    autorestart=true
    user=root

_cmd to start **sslocal**_  

    sudo sslocal -c /etc/ss.cfg -d start

***

***

**> install on Windows (client)**

***

**> install on Android (client)**

***