|Host|VM|Guest|  
|Windows|Hyper-V|[Windows][6]|  
|Windows|Hyper-V|[Ubuntu][7]|  

* VMware  
* VirtualBox  
  * [How to Increase Screen Resolution for Ubuntu in VirtualBox][2]  
    * <code>sudo apt-get install virtualbox-guest-dkms</code>



* Ubunut 
  * Hyper-V  
    * [Changing Ubuntu Screen Resolution in a Hyper-V VM][5]  
    * [Hyper-V: How to Change Screen Resolution in Ubuntu Virtual Machines][1]  
      * <code>sudo gedit /etc/default/grub</code>
      * <code>GRUB_CMDLINE_LINUX_DEFAULT="quiet splash video=hyperv_fb:1024x768"</code>
      * <code>sudo update-grub</code>
      * <code>reboot</code>  
    * additional info
      * [Possible to change Hyper-V console resolution?][3]  
      * [How to Set A Custom Screen Resolution in Ubuntu Desktop][4]   

[1]:<https://www.netometer.com/blog/?p=1695>  
[2]:<https://www.techwalla.com/articles/how-to-increase-screen-resolution-for-ubuntu-in-virtualbox>  
[3]:<https://www.tenforums.com/virtualization/27197-possible-change-hyper-v-console-resolution.html>  
[4]:<https://www.tecmint.com/set-display-screen-resolution-in-ubuntu/>  
[5]:<https://docs.microsoft.com/en-us/archive/blogs/virtual_pc_guy/changing-ubuntu-screen-resolution-in-a-hyper-v-vm>  

[6]:<Windows-Hyper--V-Windows-Resolution>
[7]:<Windows-Hyper--V-Ubuntu-Resolution>

