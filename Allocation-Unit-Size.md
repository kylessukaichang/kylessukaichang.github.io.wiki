# HDD  
* [What allocation unit size should you use for SSD?][1]
  * > Generally speaking, the smaller allocation unit size on the hard drive can help save storage space better. Although the larger allocation unit size can help save much time in reading data, it will waste some space.
# SSD
* [What allocation unit size should you use for SSD?][1]  
  * > When a large file is divided into several chunks based on the given allocation unit size, it will cost more time when reading the data. Besides, larger unit sizes can lead to more writes over time and then cause more wear and tear on your SSD.
  ## the recommended allocation unit size for SSD 
    * > the defaults: 4KB
    ### [Default cluster size for NTFS][2]
|Volume size(TB)|Default Cluster Size(KB)|
|--|--|
|Under 16|4|
|16-32|8|
|32-64|16|
|64-128|32|
|128-256|64|

[1]:<https://www.diskpart.com/articles/ssd-allocation-unit-size-7201.html#:~:text=So%2C%20the%20recommended%20allocation%20unit%20size%20for%20SSD,allocation%20unit%20size%20in%20Windows%2010%2C%208%2C%207%3F>
[2]:<https://support.microsoft.com/en-au/topic/default-cluster-size-for-ntfs-fat-and-exfat-9772e6f1-e31a-00d7-e18f-73169155af95>