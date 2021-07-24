* [RAID][7]  
  * [Just a Bunch Of Disks,JBOD][1]  
  * [RAID 0][2]  
    * Performance
  * [RAID 1][3]  
    * Redundant
  * [RAID 10(Redundant Array of Independent Disks Mode 10)][4]  
    * Performance + Redundant
  * [RAID 2][10] 
    * Most of what RAID 2 offers is now is available in modern hard disks as a standard like ECC, so there's no reason to use it.
  * [RAID 3][8] 
    * [Techopedia Explains RAID 3][11]
      * The disks must spin in sync
        * so sequential read/write (R/W) operations achieve good performance. 
      * However, random R/W operations may take heavy hits in performance.
    * [RAID-3 on the cheap -- is it possible?][12]  
      * Replied from Rob B. (Independent) Independent Advisor
        * Personally I think the Software and Hybrid are a waste of time and misleading when claims of reliability are usually made. In most cases an effective backup plan is better than these. 
        * All too often the RAID software and/or Hybrid model actually cause a failure. Or what is supposed to protect the system in drive crashes and failures ends up being the cause of them. 
        * Hardware RAID is by far the best.
  * [RAID 4][9]
    * like RAID 3, but block level, not bit level.
  * [RAID 5][5]  
    * Performance + Redundant
    * one parity computation
    * to recover from one failed drives.
  * [RAID 6][6]  
    * Performance + Redundant
    * either two parity computations instead of one or it performs the same parity computation on overlapping subsets of the data.
    * to recover from two failed drives.

[1]:<https://www.pcmag.com/encyclopedia/term/jbod>
[2]:<https://www.pcmag.com/encyclopedia/term/raid-0>
[3]:<https://www.pcmag.com/encyclopedia/term/raid-1>
[4]:<https://www.pcmag.com/encyclopedia/term/raid-10>
[5]:<https://www.pcmag.com/encyclopedia/term/raid-5>
[6]:<https://www.pcmag.com/encyclopedia/term/raid-5>
[7]:<https://www.pcmag.com/encyclopedia/term/raid>
[8]:<https://www.pcmag.com/encyclopedia/term/raid-3>
[9]:<https://www.pcmag.com/encyclopedia/term/raid-3>
[10]:<https://www.techopedia.com/definition/17275/raid-2>
[11]:<https://www.techopedia.com/definition/17274/raid-3>
[12]:<https://answers.microsoft.com/en-us/windows/forum/windows_10-hardware/raid-3-on-the-cheap-is-it-possible/bd40344e-6f1b-4e93-aab1-d781ad275f32>