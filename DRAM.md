* [圖解RAM結構與原理，系統記憶體的Channel、Chip與Bank][1]  
  >這在採用 Intel H61/H81 晶片組和傳統單channel的主機板時須特別注意，因為 Intel 限制 H61/H81 每個 channel 僅能支援 2 組 rank，而不是 4 組 rank，部分主機板每個 channel 又做了 2 組記憶體模組插槽，造成部分使用者同組 channel 放入 2 條記憶體模組時能夠辨識全部的記憶體容量（雙面單 rank 的記憶體模組），部分使用者則是僅能辨識一半的容量（雙面雙 rank 的記憶體模組）。
* [為你的設計正確選擇DDR5 DIMM類型][2]  
* [Single-, dual-, and quad-rank DIMMs][3]  
* [DIMMs - Ranking][4]  
* [SINGLE RANK MEMORY VS. DUAL RANK MEMORY (VS QUAD RANK MEMORY)][5]


[1]:<https://www.techbang.com/posts/18381-from-the-channel-to-address-computer-main-memory-structures-to-understand?page=1>  
[2]:<https://www.eettaiwan.com/20190422TA31-Is-RDIMM-or-LRDIMM-Right-for-Your-Design/>  
[3]:<https://techlibrary.hpe.com/docs/iss/DL380pGen8/setup_install/advanced/Content/138678.htm>
[4]:<https://en.wikipedia.org/wiki/DIMM#Ranking>
[5]:<https://www.oempcworld.com/support/SinglevsDualRAM.html>