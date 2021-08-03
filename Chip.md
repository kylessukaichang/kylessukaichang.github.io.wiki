* [【被行動趨勢拋棄】曾被微軟採用，全球 4 大晶片架構之一的 MIPS 宣告陣亡][1]
  * Computer Organization and Design
    * [RISC-V Edition][2] 
    * [ARM Edition][3]
  * Computer Architecture: A Quantitative Approach
    * [6th Edition][4]
      * The text now features examples from the RISC V (RISC Five) instruction set architecture, a modern RISC instruction set developed and designed to be a free and openly adoptable standard. 
      * It also includes a new chapter on domain specific architectures and an updated chapter on warehouse scale computing that features the first public information on Google's newest WSC.
    * [4th Edition][5]
      * In the fourth edition of Computer Architecture, the authors focus on this historic shift, increasing their coverage of multiprocessors and exploring the most effective ways of achieving parallelism as the key to unlocking the power of multiple processor architectures. 
      * Additionally, the new edition has expanded and updated coverage of design topics beyond processor performance, including power, reliability, availability, and dependability.
      * Case studies of latest technology from industry including
        * Sun Niagara Multiprocessor
        * AMD Opteron
          * [AMD Opteron][6]
            * Heat
              * Opteron的主體材質為陶瓷，而非Pentium 4的塑膠，理論上散熱效果會比較好。
            * RAM
              * 32位元架構最大的問題，在於僅支援4GB的記憶體定址容量
              * 64位元平臺可提供最大1TB的真實記憶體定址空間，以及256TB的虛擬記憶體定址空間  
            * RAM Controller
              * 將記憶體控制器由北橋晶片移至處理器核心，優點是在多處理器同時運作的環境下，每顆處理器都擁有專屬的記憶體通道，不會因為共享記憶體頻寬而導致效能受限。 
            * Xbar(crossbar communication architecture)
              * 過這項技術，每個處理器可透HyperTransport通道存取其他處理器控制的記憶體，以提高記憶體的使用率。  
            * HyperTransport
              * HyperTransport是採用點對點（peer-to-peer）的串列傳輸模式，晶片與晶片之間採用兩個單向連接，每個方向的匯流排寬度可以是2、4、8、16或32位元，傳輸速度從400MHz到1.6GHz。相較於PCI匯流排，HyperTransport的傳輸速率不但快了許多，最重要的是晶片間的頻寬是專屬的，資料傳送時不會因共享頻寬而降低效率。
          * [AMD Epyc][7]
            * AMD推出的x86架構伺服器微處理器產品線，中文名為「霄龍」，採用Zen微架構。
            * 2017年6月發表並開始供貨
            * 取代推出已有14年歷史的Opteron系列。
        * Pentium 4.    
* CISC
* RISC
  * MIPS
  * ARM
  * RISC-V

[1]:<https://buzzorange.com/techorange/2021/03/11/mips-give-up/>
[2]:<https://www.amazon.com/gp/product/B0714LM21Z/ref=dbs_a_def_rwt_hsch_vapi_tkin_p1_i2>
[3]:<https://www.amazon.com/gp/product/B01H1DCRRC/ref=dbs_a_def_rwt_hsch_vapi_tkin_p1_i4>
[4]:<https://www.amazon.com/gp/product/0128119055/ref=dbs_a_def_rwt_hsch_vapi_taft_p1_i2>
[5]:<https://www.amazon.com/gp/product/B07BCV898J/ref=dbs_a_def_rwt_hsch_vapi_taft_p1_i1>
[6]:<https://www.ithome.com.tw/node/30248>
[7]:<https://zh.wikipedia.org/wiki/AMD_Epyc>