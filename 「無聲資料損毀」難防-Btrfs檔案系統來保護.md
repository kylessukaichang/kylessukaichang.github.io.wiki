* [「無聲資料損毀」難防 Btrfs檔案系統來保護][1]  
  * Btrfs
    * [Ohad Rodeh. (2008, February). B-trees, Shadowing, and Clones. ACM Transactions on Storage (TOS), Volume 3 Issue 4, Article No. 2.）][2]
    * Copy-on-Write
      * WAFL
      * ZFS
    * Developer
      * Facebook
      * SUSE 
        * SUSE Linux Enterprise
          * 預設檔案系統
      * Fujitsu
      * Oracle
  * Silent Data Corruption  
    * 儲存裝置資料錯誤
      * 硬碟運作時的震動
      * 資料當初就到寫入錯誤的位置（Misdirected Write）
      * 不完全寫入（Torn Write）
      * 儲存單元不斷縮小造成的訊噪比下降
      * 高速讀寫




[1]:<https://www.netadmin.com.tw/netadmin/zh-tw/magazine/-Technology/BFF6D67A985545F78A1FB8F2A12BE9ED>
[2]:<https://dl.acm.org/doi/10.1145/1326542.1326544>