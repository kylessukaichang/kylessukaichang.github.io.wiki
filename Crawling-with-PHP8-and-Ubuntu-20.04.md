* Reference
  * [寫給PHP開發者的30堂網路爬蟲開發 系列][100]
* Host OS
  * Ubuntu 20.04.2 LTS
* Docker
  * Server Version: 20.10.8
    * <code>docker info</code>
* Ubuntu
  * Ubuntu 20.04.2 LTS
    * <code>cat /etc/issue</code>
* PHP
  * [How to Install PHP 8 on Ubuntu 20.04][1] 
    * Ubuntu 20.04  
      * <code>apt update</code>
      * <code>apt upgrade</code>
      * <code>apt-get install -y [package-name]</code>
        * unzip 
        * curl 
        * apt-transport-https 
        * apt-utils
        * git-core 
        * libcurl3-openssl-dev
    * PHP 8
      * [ondrej/php PPA repository][2]
        * [Fix ‘add-apt-repository command not found’ Error on Ubuntu and Debian][3]              
          * <code>apt-get install software-properties-common</code>  
            * >E: Unable to locate package software-properties-common
              * <code>apt-get update</code>
          * <code>add-apt-repository ppa:ondrej/php</code>
    * Apache
      * PHP as an Apache module
        * To install PHP
          * <code>apt update</code>
          * <code>apt upgrade</code>
          * <code>apt install php8.0 libapache2-mod-php8.0</code>
        * To install Apache
          * <code>apt install apache2</code>
            * >apache2 set to manually installed.
            * >E: Unable to locate package apache2
              * [How to install apache2 in Ubuntu][5]
                * <code>apt-get update</code>
                * <code>apt-get upgrade</code>
                * <code>apt-get install apache2</code> 
        * To start Apache  
          * [Differences between SysVinit, Upstart and Systemd][7]
          * <code>systemctl enable apache2</code>             
            * >Synchronizing state of apache2.service with SysV service script with /lib/systemd/systemd-sysv-install.  
              >Executing: /lib/systemd/systemd-sysv-install enable apache2    
              * <code>systemctl start apache2</code>  
                * >System has not been booted with systemd as init system (PID 1). Can't operate.
                  >Failed to connect to bus: Host is down  
                  * [Ubuntu – systemctl failed to connect to bus – docker ubuntu:16.04 container][4]
                    * >The problem now is that your init process PID 1 is /bin/bash, not systemd. Confirm with <code>ps aux</code>.
            * >bash: systemctl: command not found
              * [Fix: Systemctl Command not Found][6]
                * outdated versions of Linux operating systems
                  * not support Systemd
                  * using 
                    * SysV init
                    * Upstart
                      * <code>service apache2 start</code>  
                        * >AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set the 'ServerName' directive globally to suppress this message  
                          * <code>echo "ServerName localhost" >> /etc/apache2/apache2.conf</code>
                          * [Docker PHP-APACHE container set the ServerName directive globally][8]  
                            * <code>FROM php:7.0-apache</code>  
                            * <code>COPY . /var/www/html/</code>
                            * <code>EXPOSE 80</code> 
                            * <code>RUN echo "ServerName localhost" >> /etc/apache2/apache2.conf</code>
                            * <code>CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]</code>
                          * [Dockerfile reference][9]          
      * PHP-FPM  
        * <code>apt update</code>  
        * <code>apt install php8.0-fpm libapache2-mod-fcgid</code>  
        * <code>a2enmod proxy_fcgi setenvif</code>
        * <code>a2enconf php8.0-fpm</code>
        * <code>service apache2 restart</code>
    * Nginx  
      * [Installing PHP 8.0 with Nginx][10]  
        * <code>apt update</code>
        * <code>apt install php8.0-fpm</code>
        * <code>service php8.0-fpm status</code>  
      * [Installing Nginx][11]
        * <code>apt update</code>
        * <code>apt install nginx</code>  
      * [Creating a Server Block][12]  
        * >On Ubuntu systems, Nginx server block configuration files are located in /etc/nginx/sites-available directory. 
          * <code>server {</code>
          * <code>&nbsp;# . . . other code</code>
          * <code>&nbsp;location ~ \.php$ {</code>
          * <code>&nbsp;&nbsp;include snippets/fastcgi-php.conf;</code>
          * <code>&nbsp;&nbsp;fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;</code>
          * <code>&nbsp;}</code>
          * <code>}</code>
        * >They can be enabled by creating symbolic links to the /etc/nginx/sites-enabled directory, which Nginx read during the startup.  
    * [Installing PHP extensions][13]          
      * <code>apt install php8.0-[extname]</code>   
        * php8.0-common 
        * php8.0-cli 
        * php8.0-curl
        * php8.0-xml 
        * php8.0-dom 
        * php8.0-xsl 
        * php8.0-json  
          * >Package php8.0-json is a virtual package provided by:  
            * >php8.0-phpdbg 8.0.9-1+ubuntu20.04.1+deb.sury.org+1  
            * >php8.0-fpm 8.0.9-1+ubuntu20.04.1+deb.sury.org+1  
            * >php8.0-cli 8.0.9-1+ubuntu20.04.1+deb.sury.org+1  
            * >php8.0-cgi 8.0.9-1+ubuntu20.04.1+deb.sury.org+1  
            * >libphp8.0-embed 8.0.9-1+ubuntu20.04.1+deb.sury.org+1  
            * >libapache2-mod-php8.0 8.0.9-1+ubuntu20.04.1+deb.sury.org+1  
          * >You should explicitly select one to install.  
          * >E: Package 'php8.0-json' has no installation candidate  
        * php8.0-mbstring 
        * php8.0-zip  
      * [» Ubuntu » Packages » php8.0][14]  
    * [Composer][15]
      * A Dependency Manager for PHP
      * <code>pwd</code>
        * /root/
          * <code>curl -sS https://getcomposer.org/installer | php</code>
            * <code>php ~/composer.phar require guzzlehttp/guzzle:^6.2</code>
            * <code>php ~/composer.phar require symfony/dom-crawler:^4.3</code>
            * <code>php ~/composer.phar require symfony/css-selector:^4.3</code>  
* Visual Studio Code
  * [Visual Studio Code Insiders][18]
    * With the upcoming January 2016 release, we are introducing a new Insiders build that installs side by side with the monthly, stable VS Code release.
  * [Developing inside a Container][16]  
    * [System Requirements][19]  
      * Local:
        * Linux: 
          * [Docker CE/EE][24] 18.06+  
            * Docker Community Edition  
            * Docker Enterprise Edition
          * [Docker Compose][23] 1.21+. 
            * Compose is a tool for defining and running multi-container Docker applications. 
            * **The Ubuntu snap package is not supported**
              * [Linux Mint決定不支援Ubuntu Snap][27]
              * CANONICAL 
                * [Snapcraft store][28] 
              * [“snap install docker-compose” Code Answer’s][29]            
      * Containers:
        * x86_64 / ARMv7l (AArch32) / ARMv8l (AArch64) 
          * Ubuntu 16.04+
    * [Installation][20]        
      1. Install and configure Docker 
         * Linux:
           1. 1. official install instructions for Docker CE/EE for your distribution  
                 * [Install Docker Engine on Ubuntu][25] 
                   * OS requirements
                   * Uninstall old versions
                   * Supported storage drivers
                   * Installation methods
                     * Install using the repository
                       * Set up the repository
                       * Install Docker Engine
                       * Upgrade Docker Engine
              2. Docker Compose directions  
                 * Introduction
                   * a tool for defining and running multi-container Docker applications. 
                   * to use a YAML file to configure your application’s services. 
                   * with a single command, you create and start all the services from your configuration.
                 * [Install Docker Compose][26]  
                   * Prerequisites 
                     * On Linux systems, to install Docker Compose after installing Docker.
                   * Install Compose
                     * Install Compose on Linux systems
                       * Docker Compose binary
                         * [Compose repository release page on GitHub][32]
                           * <code>sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose</code>
                             * substitute 1.29.2 with the version of Compose you want to use.
                           * <code>sudo chmod +x /usr/local/bin/docker-compose</code>
                           * <code>docker-compose --version</code> 
                             * >docker-compose version 1.29.2, build 5becea4c
                           * <code>docker-compose start</code> 
                             * >ERROR: 
                               >Can't find a suitable configuration file in this directory or any
                               >parent. Are you in the right directory?
                               >Supported filenames: docker-compose.yml, docker-compose.yaml, compose.yml, compose.yaml
                           * <code>sudo snap remove docker && sudo apt install docker.io docker-compose</code>
                             * >
                   * [Alternative install options][31]
                     * pip Python package manager
                     * installing Compose as a container. 
                   * Upgrading  
                     * as of version 1.3, Compose uses Docker labels to keep track of containers, and your containers need to be recreated to add the labels.
                       * <code>docker-compose migrate-to-labels</code>
                   * Uninstallation  
                     * <code>sudo rm /usr/local/bin/docker-compose</code>
           2. <code>sudo usermod -aG docker $USER</code>
           3. Sign out and back in again so your changes take effect.
      2. Install Visual Studio Code  
         * [Debian and Ubuntu based distributions][30]
      3. Install the Remote Development extension pack.
    * [Working with Git][21]
      * to set up consistent line endings
        * tips and tricks
      * Sharing Git credentials with your container 
        * Git credential manager
        * SSH keys
    * [Working with Containers][22] 
      * Remote - Containers extension
        * full-time development environment
        * attach to a running container
  * [Remote development in Containers][17]  
 

[1]:<https://linuxize.com/post/how-to-install-php-8-on-ubunhttps://packages.ubuntu.com/search?keywords=php8.0tu-20-04/>
[2]:<https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa>
[3]:<https://itsfoss.com/add-apt-repository-command-not-found/>
[4]:<https://itectec.com/ubuntu/ubuntu-systemctl-failed-to-connect-to-bus-docker-ubuntu16-04-container/>
[5]:<https://stackoverflow.com/questions/34469156/how-to-install-apache2-in-ubuntu>
[6]:<https://appuals.com/fix-systemctl-command-not-found/>
[7]:<https://www.computernetworkingnotes.com/linux-tutorials/differences-between-sysvinit-upstart-and-systemd.html>
[8]:<https://stackoverflow.com/questions/48868357/docker-php-apache-container-set-the-servername-directive-globally/48868602>
[9]:<https://docs.docker.com/engine/reference/builder/>
[10]:<https://linuxize.com/post/how-to-install-php-8-on-ubuntu-20-04/#installing-php-80-with-nginx>
[11]:<https://ubuntu.com/tutorials/install-and-configure-nginx#2-installing-nginx>
[12]:<https://linuxize.com/post/how-to-set-up-nginx-server-blocks-on-ubuntu-20-04/#creating-a-server-block>
[13]:<https://linuxize.com/post/how-to-install-php-8-on-ubuntu-20-04/#installing-php-80-with-nginx>
[14]:<https://packages.ubuntu.com/search?keywords=php8.0>
[15]:<https://getcomposer.org/>
[16]:<https://code.visualstudio.com/docs/remote/containers>
[17]:<https://code.visualstudio.com/docs/remote/containers-tutorial>
[18]:<https://code.visualstudio.com/blogs/2016/02/01/introducing_insiders_build>
[19]:<https://code.visualstudio.com/docs/remote/containers#_system-requirements>
[20]:<https://code.visualstudio.com/docs/remote/containers#_installation>
[21]:<https://code.visualstudio.com/docs/remote/containers#_working-with-git>
[22]:<https://code.visualstudio.com/docs/remote/containers#_working-with-containers>
[23]:<https://docs.docker.com/compose/>
[24]:<https://www.docker.com/blog/docker-enterprise-edition/>
[25]:<https://docs.docker.com/engine/install/ubuntu/>
[26]:<https://docs.docker.com/compose/install/>
[27]:<https://www.ithome.com.tw/news/138756>
[28]:<https://snapcraft.io/store>
[29]:<https://www.codegrepper.com/code-examples/shell/snap+install+docker-compose>
[30]:<https://code.visualstudio.com/docs/setup/linux#_debian-and-ubuntu-based-distributions>
[31]:<https://docs.docker.com/compose/install/#alternative-install-options>
[32]:<https://github.com/docker/compose/releases>
[100]:<https://ithelp.ithome.com.tw/users/20103975/ironman/2903>
