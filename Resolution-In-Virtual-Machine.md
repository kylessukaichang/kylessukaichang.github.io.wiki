* Ubunut 
  * Hyper-V  
    * [Hyper-V: How to Change Screen Resolution in Ubuntu Virtual Machines][1]  
      * <code>sudo gedit /etc/default/grub</code>
      * <code>GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=hyperv_fb:1024x768"</code>
      * <code>sudo update-grub</code>
      * <code>reboot</code>  
    * additional info
      * [Possible to change Hyper-V console resolution?][3]  
      * [How to Set A Custom Screen Resolution in Ubuntu Desktop][4]  
  * VirtualBox  
    * [How to Increase Screen Resolution for Ubuntu in VirtualBox][2]  
      * <code>sudo apt-get install virtualbox-guest-dkms</code>
  * VMWare  

[1]:<https://www.netometer.com/blog/?p=1695>  
[2]:<https://www.techwalla.com/articles/how-to-increase-screen-resolution-for-ubuntu-in-virtualbox>  
[3]:<https://www.tenforums.com/virtualization/27197-possible-change-hyper-v-console-resolution.html>  
[4]:<https://www.tecmint.com/set-display-screen-resolution-in-ubuntu/>    

