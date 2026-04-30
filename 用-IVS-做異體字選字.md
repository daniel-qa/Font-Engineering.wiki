**IVS** (**Ideographic Variation Sequence**) 在 Unicode 中的定義，這套注音規格主要使用的是 **Variation Selectors Supplement（異體字選擇子補充區）** 的碼位。

* 1 . 異體字選擇子 (Variation Selectors)

Unicode 定義了兩組主要的選擇子。在注音 IVS 規格中，主要使用 VS17 ~ VS32：

區段名稱：**Variation Selectors Supplement**

碼位範圍：**U+E0100 至 U+E01EF**

注音規格具體使用：通常從 U+E01E1 (VS34) 開始往後編排不同的讀音。


| 選擇子名稱 | Unicode 碼位 | 規格用途 (範例) |
|------------|--------------|----------------|
| VS17       | U+E0100      | 傳統 IVS / IVD 常用起點 |
| VS34       | U+E01E1      | 第一個破音（如「會」的 ㄎㄨㄞˋ） |
| VS35       | U+E01E2      | 第二個破音（如「會」的 ㄏㄨㄟˇ） |
| VS36       | U+E01E3      | 第三個破音，以此類推 |

**Unicode 標準中，U+E0100 之後的這組碼位（屬於 第 14 平面 / Plane 14）專門用於：**

**IVS (Ideographic Variation Sequence)：用於漢字異體字。**

**SVS (Standardized Variation Sequence)：用於標準化變體（如數學符號、繪文字）。**

「字嗨網」與源流明體這套系統，是「借用」了 **VS17 ~ VS256 的擴展能力**，將其對應到**字型內部的 GSUB (Glyph Substitution) 表**。

**當渲染引擎偵測到 漢字 + U+E01Ex 時，它不會把 VS 顯示出來，而是去字型庫抓取對應的注音 glyph。**

***


* 注音字型 

(源流明體)

https://github.com/ButTaiwan/genryu-font



* 「字嗨網」作法

https://buttaiwan.github.io/bpmfvs/

注音 IVS 規格這個規格借用 IVS 技術，在漢字後方加上「異體字選擇子」，去選擇不同的破音（讀音）。

舉例來說，**「會」字（U+6703）本身顯示預設讀音「ㄏㄨㄟˋ」，當後方跟著 U+E01E1 時則顯示「ㄎㄨㄞˋ」，跟著 U+E01E2 時顯示「ㄏㄨㄟˇ」。**

所有讀音都收錄在同一個字型檔裡。 [GitHub](https://github.com/ButTaiwan/bpmfvs)

