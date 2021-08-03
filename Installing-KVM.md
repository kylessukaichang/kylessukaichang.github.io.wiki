* [KVM][30]
  * KVM is a full virtualization solution for the AMD64/Intel 64 and the z Systems architectures supporting hardware virtualization.
  * VM Guests (virtual machines), virtual storage, and virtual networks can be managed with QEMU tools directly, or with the libvirt-based stack. 
    * The QEMU tools include qemu-system-ARCH, the QEMU monitor, qemu-img, and qemu-ndb. 
    * A libvirt-based stack includes libvirt itself, along with libvirt-based applications such as virsh, virt-manager, virt-install, and virt-viewer.
* [Installing KVM/QEMU on CentOS 8 for Virtualization][1]
  * libvirtd
    * [Starting and Stopping libvirtd][2] 
      * The communication between the virtualization solutions (KVM, Xen, LXC) and the libvirt API is managed by the daemon libvirtd, which needs to run on the VM Host Server. 
      * libvirt client applications such as virt-manager, possibly running on a remote machine, communicate with libvirtd running on the VM Host Server, which services the request using native hypervisor APIs. 
  * [virsh][3]
    * management user interface
      * Virtualization Support
  * [virt-viewer][4]
    * If you are using an interactive graphical installation, you must have virt-viewer installed before you run virt-install.
  * [virt-install][5]
    * You can use the virt-install command to create virtual machines and install operating system on those virtual machines from the command line.
  * [virt-manager][6]/Virtual Machine Manager
    * The Virtual Machine Manager, also known as virt-manager, is a graphical tool for creating and managing guest virtual machines. 
  * KVM
  * QEMU
* [What are the differences between qemu-kvm and qemu-kvm-rhev and all sub-packages?][20]


[1]:<https://linuxhint.com/kvm_qemu_centos8_install>
[2]:<https://doc.opensuse.org/documentation/leap/archive/42.1/virtualization/html/book.virt/cha.libvirt.overview.html>
[3]:<https://libvirt.org/manpages/virsh.html>
[4]:<https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/virtualization_deployment_and_administration_guide/sect-guest_virtual_machine_installation_overview-creating_guests_with_virt_install>
[5]:<https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/virtualization_deployment_and_administration_guide/sect-guest_virtual_machine_installation_overview-creating_guests_with_virt_install>
[6]:<https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/virtualization_getting_started_guide/chap-virtualization_manager-introduction>
[20]:<https://access.redhat.com/solutions/629513>
[30]:<https://documentation.suse.com/sles/12-SP4/html/SLES-all/cha-kvm-intro.html>