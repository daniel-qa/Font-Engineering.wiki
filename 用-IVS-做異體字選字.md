用 IVS 做異體字選字

IVS (Ideographic Variation Sequence) 在 Unicode 中的定義，這套注音規格主要使用的是 **Variation Selectors Supplement（異體字選擇子補充區）** 的碼位。


***


* 注音字型 

(源流明體)

https://github.com/ButTaiwan/genryu-font



* 「字嗨網」作法

https://buttaiwan.github.io/bpmfvs/

注音 IVS 規格這個規格借用 IVS 技術，在漢字後方加上「異體字選擇子」，去選擇不同的破音（讀音）。

舉例來說，**「會」字（U+6703）本身顯示預設讀音「ㄏㄨㄟˋ」，當後方跟著 U+E01E1 時則顯示「ㄎㄨㄞˋ」，跟著 U+E01E2 時顯示「ㄏㄨㄟˇ」。**

所有讀音都收錄在同一個字型檔裡。 [GitHub](https://github.com/ButTaiwan/bpmfvs)

