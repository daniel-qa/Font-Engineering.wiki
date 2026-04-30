在 Unicode 編碼系統中，Surrogate Pair（代理對） 是 UTF-16 用來表示「增補平面字元」（Supplementary Characters）的一種機制。

**由於 UTF-16 最初設計時僅使用 16 位元（2 個位元組），這只能表示 $2^{16} = 65,536$ 個字元，也就是所謂的 基本多語言平面 (BMP, Basic Multilingual Plane)**。但隨著 Unicode 收錄的字元（如罕用漢字、表情符號 Emoji）**超過這個範圍，就必須使用「代理對」來擴充**。


* **1 . 運作原理一個 Surrogate Pair 由兩個 16 位元的程式碼單元（Code Units）組成，總共佔用 32 位元：**

**高位代理 (High Surrogate): 範圍從 U+D800 到 U+DBFF。**

**低位代理 (Low Surrogate): 範圍從 U+DC00 到 U+DFFF。**

**這兩個範圍在 Unicode 中是被保留的，不會分配給任何單一字元，因此當程式解析到這類數值時，就知道它必須與下一個單元組合才能解碼出正確的字元。**