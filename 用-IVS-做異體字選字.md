**IVS (Ideographic Variation Sequence) **在 Unicode 中的定義，這套注音規格主要使用的是 **Variation Selectors Supplement（異體字選擇子補充區）** 的碼位。

* 1 . 異體字選擇子 (Variation Selectors)

Unicode 定義了兩組主要的選擇子。在注音 IVS 規格中，主要使用 VS17 ~ VS32：

區段名稱：**Variation Selectors Supplement**

碼位範圍：**U+E0100 至 U+E01EF**

注音規格具體使用：通常從 U+E01E1 (VS34) 開始往後編排不同的讀音。


***


* 注音字型 

(源流明體)

https://github.com/ButTaiwan/genryu-font



* 「字嗨網」作法

https://buttaiwan.github.io/bpmfvs/

注音 IVS 規格這個規格借用 IVS 技術，在漢字後方加上「異體字選擇子」，去選擇不同的破音（讀音）。

舉例來說，**「會」字（U+6703）本身顯示預設讀音「ㄏㄨㄟˋ」，當後方跟著 U+E01E1 時則顯示「ㄎㄨㄞˋ」，跟著 U+E01E2 時顯示「ㄏㄨㄟˇ」。**

所有讀音都收錄在同一個字型檔裡。 [GitHub](https://github.com/ButTaiwan/bpmfvs)

