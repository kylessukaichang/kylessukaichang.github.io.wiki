Host OS:Windows  
VM:Hyper-V  
Guest OS:Windows  
 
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

[3]:<https://www.tenforums.com/virtualization/27197-possible-change-hyper-v-console-resolution.html>  
[4]:<https://www.tecmint.com/set-display-screen-resolution-in-ubuntu/>  
[5]:<https://docs.microsoft.com/en-us/archive/blogs/virtual_pc_guy/changing-ubuntu-screen-resolution-in-a-hyper-v-vm>  