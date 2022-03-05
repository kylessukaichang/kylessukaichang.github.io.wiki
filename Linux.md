* GUI
  * X Windows System  
  * Window Manager  
  * Desktop Environment  
* boot manager/boot loader  
  * [Learn Linux 101: Install a boot manager][5]  
    * > A boot manager or boot loader is the intermediate piece of code that helps the hardware and firmware of your system load an operating system for you.  
  * [GRUB][6] (GNU GRUB/GRand Unified Boot loader)
    * GRUB. Conf
  * LILO
  * GRUB and LILO 
    * [Difference Between GRUB and LILO (With Table)][2]
    * [GRUB和LILO的區別，這文章就是最好的回答。][3]  
      * 引導加載程序
        * 必須在MBR上安裝單獨的引導加載程序，並配置它將控制權轉交給二級引導加載程序。
        * 主引導加載程序（primary boot loader）  
          * 安裝在 MBR 上的第一階段引導加載程序
        * 二級引導加載程序（secondary boot loader）。
          * 安裝在可引導分區的第一階段引導加載程序。
* [Linux的開機流程分析][4]
* [The Linux Directory Structure, Explained][1]

[Archive](Archive-Linux)


[1]:<https://www.howtogeek.com/117435/htg-explains-the-linux-directory-structure-explained/>
[2]:<https://askanydifference.com/difference-between-grub-and-lilo/>
[3]:<http://www.unixlinux.online/unixlinux/unixzs/gyunix/201702/25635.html>
[4]:<https://linux.vbird.org/linux_basic/centos7/0510osloader.php>  
[5]:<https://developer.ibm.com/tutorials/l-lpic1-102-2/>
[6]:<http://www.gnu.org/software/grub/>