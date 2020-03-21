# Linux Boot Process
## overview
![Figure 1. The 20,000-foot view of the Linux boot process](https://developer.ibm.com/developer/articles/l-linuxboot/images/fig1.gif) [source][6]

### BIOS

### boot loader
A boot loader, also called a boot manager, is a small program that places the operating system (OS) of a computer into memory. [source][1]

### MBR
### GRUB/LILO

### Kernel 
#### Kernel Image in the Linux Boot Process
When the images are loaded, the second-stage boot loader passes control to the kernel image and the kernel is decompressed and initialized. [source][7]
#### /boot/vmlinuz, /boot/vmlinuz-kernel-version
Normally the kernel or symbolic link to the kernel. [source][2]

### Inside the Linux boot process
[Article][3]  
[Summary][4]  
[Complementary][5]   

[1]: <https://searchdatacenter.techtarget.com/definition/boot-loader-boot-manager>
[2]: <https://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/boot.html>
[3]: <https://developer.ibm.com/technologies/linux/articles/l-linuxboot/>
[4]: <[Summary]Inside-the-Linux-boot-process>
[5]: <[Complementary]Inside-the-Linux-boot-process>
[6]: <https://developer.ibm.com/technologies/linux/articles/l-linuxboot/>
[7]: <https://developer.ibm.com/technologies/linux/articles/l-linuxboot/>