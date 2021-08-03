* [Installing KVM/QEMU on CentOS 8 for Virtualization][1]
  * libvirtd
    * [Starting and Stopping libvirtd][2] 
      * The communication between the virtualization solutions (KVM, Xen, LXC) and the libvirt API is managed by the daemon libvirtd, which needs to run on the VM Host Server. 
      * libvirt client applications such as virt-manager, possibly running on a remote machine, communicate with libvirtd running on the VM Host Server, which services the request using native hypervisor APIs. 
  * [virsh][3]
    * management user interface
      * Virtualization Support
  * [virt-viewer][4]
  * [virt-install][5]
  * KVM
  * QEM
  * Virtual Machine Manager

[1]:<https://linuxhint.com/kvm_qemu_centos8_install>
[2]:<https://doc.opensuse.org/documentation/leap/archive/42.1/virtualization/html/book.virt/cha.libvirt.overview.html>
[3]:<https://libvirt.org/manpages/virsh.html>