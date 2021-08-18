* [The Docker Ecosystem: An Introduction to Common Components][43]
* [Containerized Docker Application Lifecycle with Microsoft][41]
* [Install Docker on Windows Server 2019][40]  
  * > In this series, we will try to sort out confusing topics such as Docker Engine Enterprise Edition (EE) vs. Docker Enterprise, Docker Engine Community Edition (CE) vs. Docker Desktop, dockerd vs. docker vs. containerd vs. runc, and so on.  
* [How To Install and Use Docker on Ubuntu 16.04][42]
* [用30天來介紹和使用 Docker 系列][44]  
  * <code>docker run --net</code>
    * Networking
      * none
      * container：172.17.0.2
      * host
      * bridge
      * overlay 
# DCA Exam
* [All You Need To Know About Docker Certified Associate (DCA) Exam][57] 
* [Introducing the Docker Certification Program for Infrastructure, Plugins and Containers][58]
# Virtualization 
* Containers on Windows 
  * Concepts 
    * Networking 
      * [Windows container networking][45]  
        * docker docs
          * [Networking overview][49]
        * Each container has a virtual network adapter (vNIC) which is connected to a Hyper-V virtual switch (vSwitch).
        * [Unsupported features and network options][51]
      * [Network topologies and drivers][46]
        * Docker CLI Command on Windows
          * <code>docker network create -d \<NETWORK DRIVER TYPE\> \<NAME\></code>
        * [nat][52]
          * default network
            * The default internal IP prefix
              * 172.16.0.0/16
          * be connected to an internal Hyper-V switch
          * receive an IP address from the user-specified (--subnet) IP prefix
          * Port forwarding / mapping from the container host to container endpoints is supported.
        * overlay
        * transparent
          * preexisting network created by PowerShell or Hyper-v Manager.
          * be directly connected to the physical network through an external Hyper-V switch. 
            * IPs from the physical network
              * be assigned statically (requires user-specified --subnet option)
              * dynamically using an external DHCP server. 
          * in a virtualization scenario (container host is a VM) MAC address spoofing is required.
            * connecting your container hosts over a transparent network is not supported on Azure VMs.
          * <code>docker network create -d "transparent" --subnet 10.244.0.0/24 --gateway 10.244.0.1 -o com.docker.network.windowsshim.vlanid=7 -o com.docker.network.windowsshim.dnsservers="10.244.0.7" my_transparent</code>  
            * The virtual machine's operating system has attempted to enable promiscuous mode on adapter 'Ethernet0'. This is not allowed for security reasons.
Please go to the Web page "http://vmware.com/info?id=161" for help enabling promiscuous mode in the virtual machine.
              * [Promiscuous mode][53]  
                * > for a wired network interface controller (NIC) or wireless network interface controller (WNIC) that causes the controller to pass all traffic it receives to the central processing unit (CPU) rather than passing only the frames that the controller is specifically programmed to receive.
              * [Using Virtual Ethernet Adapters in Promiscuous Mode on a Linux Host (287)][54]  
                * [Creating a group in linux][55]
                * [How to add existing user to an existing group?][56]
                * <code>chgrp newgroup /dev/vmnet0</code>
                * <code>chmod g+rw /dev/vmnet0</code>
                  * where newgroup is the group that should have the ability to set vmnet0 to promiscuous mode.
        * l2bridge
        * l2tunnel.
      * [Network isolation and security][47]
      * [Configure advanced networking options][48]        
# Windows Server Core
* [Windows Server Core][50]
  * Pull Command
    * <code>docker pull mcr.microsoft.com/windows/servercore</code>

# ASP.Net Core Docker Image
* introduction
  * [ASP.NET Core 的 Docker 映像][1]  
  * [容器化 .NET Core 應用程式][2] 
  * [開始使用：準備適用於容器的 Windows][3]
  * [開始使用：執行您的第一個 LCOW 容器][4]
* trouble shooting
  * [docker: “build” requires 1 argument. See 'docker build --help'][9]
    * > You need to add a dot, which means to use the Dockerfile in the local directory.  
      > For example:  
      > docker build -t mytag .     
  * [docker: error during connect: In the default daemon configuration on Windows, the docker client must be run with elevated privileges to connect][10]
    * > Get-Service docker | Restart-Service  
      > Get-WinEvent -logname application | where ProviderName -eq docker | sort TimeCreated   
  * [docker : docker: Error response from daemon: Conflict. The container name "/myapp" is already in use by container
 "8741ad629e4e51dbffe7f3a7fc658a256775f4494fd3ad18ad7df084819ae049". You have to remove (or rename) that containe
r to be able to reuse that name.][11]
    * > Instead of command: docker run  
      > You should use:  
      > docker start **CONTAINER ID**  
      > because the container is already exist  
# nano server
# nginx
* Introduction  
  * [LCOW: Linux Containers on Windows][20]
* trouble shooting
  * [Why is nginx not starting in Windows Server 2019 docker container?][30]  
    * KB4532691
      * [February 11, 2020—KB4532691 (OS Build 17763.1039)][32]
  * [Docker: “no matching manifest for windows/amd64 in the manifest list entries”][31]
  * install-windowsfeature : A prerequisite check for the Hyper-V feature failed.
    * VMWare 
      * Virtual Machine
        * Virtual Machine Settings
          * Hardware
            * Processors
              * Virtualization Engine


[1]:<https://docs.microsoft.com/zh-tw/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-5.0#run-in-a-windows-container>
[2]:<https://docs.microsoft.com/zh-tw/virtualization/windowscontainers/quick-start/building-sample-app>
[3]:<https://docs.microsoft.com/zh-tw/virtualization/windowscontainers/quick-start/set-up-environment?tabs=Windows-Server>
[4]:<https://docs.microsoft.com/zh-tw/virtualization/windowscontainers/quick-start/run-your-first-container>
[9]:<https://stackoverflow.com/questions/28996907/docker-build-requires-1-argument-see-docker-build-help>
[10]:<https://stackoverflow.com/questions/67160140/docker-error-during-connect-in-the-default-daemon-configuration-on-windows-th>
[11]:<https://stackoverflow.com/questions/31676155/docker-error-response-from-daemon-conflict-already-in-use-by-container>
[20]:<https://sebastiangogola.com/lcow-linux-containers-on-windows/>
[30]:<https://stackoverflow.com/questions/60426211/why-is-nginx-not-starting-in-windows-server-2019-docker-container>
[31]:<https://stackoverflow.com/questions/48066994/docker-no-matching-manifest-for-windows-amd64-in-the-manifest-list-entries>
[32]:<https://support.microsoft.com/en-us/topic/february-11-2020-kb4532691-os-build-17763-1039-bcb1a6dc-c423-4638-37b9-e614272e48a5>
[40]:<https://4sysops.com/archives/install-docker-on-windows-server-2019/>
[41]:<https://download.microsoft.com/download/7/6/8/768E8E11-1C4B-4C5C-9211-96918C324722/Containerized%20Docker%20Application%20Lifecycle%20with%20Microsoft%20Platform%20and%20Tools%20(eBook).pdf>
[42]:<https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04>
[43]:<https://www.digitalocean.com/community/tutorials/the-docker-ecosystem-an-introduction-to-common-components>
[44]:<https://ithelp.ithome.com.tw/users/20103456/ironman/1320>
[45]:<https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/architecture>
[46]:<https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/network-drivers-topologies>
[47]:<https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/network-isolation-security>
[48]:<https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/advanced>
[49]:<https://docs.docker.com/network/>
[50]:<https://hub.docker.com/_/microsoft-windows-servercore>
[51]:<https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/architecture#unsupported-features-and-network-options>
[52]:<https://docs.microsoft.com/en-us/virtualization/windowscontainers/container-networking/network-drivers-topologies#nat-network-driver>
[53]:<https://en.wikipedia.org/wiki/Promiscuous_mode>
[54]:<https://kb.vmware.com/s/article/287>
[55]:<https://linuxize.com/post/how-to-create-groups-in-linux/#creating-a-group-in-linux>
[56]:<https://askubuntu.com/questions/79565/how-to-add-existing-user-to-an-existing-group>
[57]:<https://medium.com/bb-tutorials-and-thoughts/all-you-need-to-know-about-docker-certified-associate-dca-exam-21dd2ccadbc0>
[58]:<https://www.docker.com/blog/announcing-docker-certified/>