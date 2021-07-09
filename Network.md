* [Proxy server][4]
  * gateway/tunneling proxy 
    * passes unmodified requests and responses
  * forward proxy
  * reverse proxy  
    * load-balancing
    * authentication
    * decryption 
    * caching
  * open proxy
    * Anonymous proxy  
      * [Tor][5]
    * Transparent proxy

* 檢視自架網站首頁
  1. ping localhost
  2. ping 127.0.0.1
  3. ping ip address
  4. ping gateway
  5. service httpd start
  6. Firewall
  7. /etc/selinux/config/  
       1. SELINUX = disabled  
* Reference
  * [How to Enable Apache Userdir Module on RHEL/CentOS][1]  
  * [Enable UserDir with Centos 6 and SELinux][2]  

* Web Server　
  * Nginx
  * Apache
    * [Directory Access Control][3]  
      * SSL
        * [Setup HTTPS for Apache Server (Windows)][6]  
        * [How to Setup HTTPS for Apache 2.4 on Ubuntu 16.04LTS][7]  
        * [How to enable https on Apache CentOS][8]  

* SSL  
  * [How to Install and Update OpenSSL on CentOS 6 / CentOS 7][9]
* Firewall
  * [How To Set Up a Basic Iptables Firewall on Centos 6][10]
    


[1]:<https://www.tecmint.com/enable-apache-userdir-module-on-rhel-centos-fedora/>  
[2]:<http://blog.asiantuntijakaveri.fi/2014/12/enable-userdir-with-centos-6-and-selinux.html>  
[3]:<https://www3.ntu.edu.sg/home/ehchua/programming/howto/Apache_HowToConfigure.html#zz-2.1>
[4]:<https://en.wikipedia.org/wiki/Proxy_server#Tor_onion_proxy_software>  
[5]:<https://en.wikipedia.org/wiki/Tor_(network)>  
[6]:<https://www3.ntu.edu.sg/home/ehchua/programming/howto/Apache_HowToConfigure.html#zz-4.>
[7]:<https://www3.ntu.edu.sg/home/ehchua/programming/howto/Ubuntu_HowTo.html#https>
[8]:<https://www.techrepublic.com/article/how-to-enable-https-on-apache-centos/>  
[9]:<https://webhostinggeeks.com/howto/how-to-install-and-update-openssl-on-centos-6-centos-7/> 
[10]:<https://www.digitalocean.com/community/tutorials/how-to-set-up-a-basic-iptables-firewall-on-centos-6>
