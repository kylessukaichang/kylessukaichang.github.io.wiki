* [Nested Virtualized Windows Server 2016 Hyper-V Cluster LAB][1]  
  * [System Center Virtual Machine Manager (VMM)][4]  
  * virtual machine (VM) template  
    1. To create a vm template
       1. To create a vm, to install windows, and to update.
       2. [Sysprep (Generalize) a Windows installation][5]  
          1. To run Sysprep from C:WindowsSystem32Sysprep folder
          2. to select the option to Generalize
          3. to select Shutdown from the drop down menu.  
       3. To export the VM.
    2. To use a vm template
       1. To create new VM without the disks, to Attach a virtual hard disk later. 
       2. To copy template vm, to rename as the default vm, and to move to the default vm folder. 
       3. In setting, to select SCSI Controller, to highlight Hard Disk, to click add, and to click apply.
       4. In firmware, to move up the Hard Disk as the first boot entry.
* [Nested Virtualized Windows Server 2016 Hyper-V Cluster LAB – Scenario 1][2]  
* [Nested Virtualized Windows Server 2016 Hyper-V Cluster LAB – Scenario 2][3]  

[1]:<https://www.taamneh.com/2017/01/12/how-to-create-a-hyper-v-vm-template/>
[2]:<https://www.taamneh.com/2017/01/28/nested-virtualized-windows-server-2016-hyper-v-cluster-lab-scenario-1/>
[3]:<https://www.taamneh.com/2017/01/30/nested-virtualized-windows-server-2016-hyper-v-cluster-lab-scenario-2/>  
[4]:<https://docs.microsoft.com/en-us/system-center/orchestrator/integration-pack-for-virtual-machine-manager?view=sc-orch-2019>  
[5]:<https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/sysprep--generalize--a-windows-installation>  