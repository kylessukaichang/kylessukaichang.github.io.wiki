# Raspberry Pi
# Compute Module
# Cluster
  * [Jeff Geerling][6]
    * [Ep 1 - Introduction to Clustering][8].
      * Software
        * Ansible
          * to install a common software stack across the servers to run Drupal.
            * 'LAMP' stack
            * Drupal
              * content management software. 
        * Kubernetes
      * bare metal server v.s virtual machine
        * managing 'bare metal' servers instead of virtual machines also requires more discipline for 
           * provisioning
           * networking
           * orchestration. 
        * above are very helpful in many modern IT jobs
    * [Ep 2 - Setting up the Cluster][9]
      * OS
        * Raspbian Lite
        * Ubuntu's 64-bit ARM distribution
        * HypriotOS
          * an OS meant for container workloads and that is easy to configure 'headless' (like we'll do with the Turing Pi in a bit)
      * Hardware
        * TURING PI
          * prototype
          * TURING PI 1
          * [TURING PI 2][10]
            * With up to 32 GB of RAM per cluster unit
            * the first node can be used to run the desktop version of the OS, for example Ubuntu Desktop 20.04 LTS.
            * The remaining 3 nodes can be used for compilation, testing, debugging tasks, and development of cloud-native solutions for ARM clusters.


    * Ep 3 - Installing Kubernetes (K3s) on the Turing Pi
    * Ep 4 - Minecraft, Pi-hole, Grafana + MORE!
    * Ep 5 - Benchmarking the Turing Pi
    * Ep 6 - Turing Pi Review 
# IO
* [Compute Module 4 IO Board][5]
  * [Jeff Geerling][6]
    * [16 Drives, 1 Pi][1] 
      * LIS
        * [MegaRaid][2]
          * > MegaRAID SAS is the current high-end RAID controllers series by LSI. 
            * > It is fully hardware RAIDs controllers supporting RAID5
            * >at least, with SAS or SATA interfaces.
          * [MegaCLI Commands to StorCLI Command Conversion][3]
            * MegaCLI
            * [StorCLI][4]
              * > StorCLI is the successor of the MegaCLI and allows Command Line Tools to manage and control LSI MegaRAID controllers. 
# Rack
  * [Review: MyElectronics Raspberry Pi hot-swap rack system][7]

[1]:<https://www.youtube.com/watch?v=afnszOuWt74>
[2]:<https://raid.wiki.kernel.org/index.php/MegaRaid>
[3]:<https://www.broadcom.com/support/knowledgebase/1211161499760/lsi-command-line-interface-cross-reference-megacli-vs-twcli-vs-s>
[4]:<https://www.thomas-krenn.com/en/wiki/StorCLI_commands>
[5]:<https://www.raspberrypi.org/products/compute-module-4-io-board/>
[6]:<Jeff-Geerling>
[7]:<https://www.jeffgeerling.com/blog/2021/review-myelectronics-raspberry-pi-hot-swap-rack-system>
[8]:<https://www.jeffgeerling.com/blog/2020/raspberry-pi-cluster-episode-1-introduction-clusters>
[9]:<https://www.jeffgeerling.com/blog/2020/raspberry-pi-cluster-episode-2-setting-cluster>
[10]:<https://turingpi.com/v2/>