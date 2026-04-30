* **JavaScript 使用 UTF-16**

**UTF-16 的 1 個 code unit = 2 bytes（16 bits）。**

```
"少"  →  1 code unit  →  2 bytes
IVS   →  2 code units →  4 bytes
```

```
const s = "少\u{E0100}"
 
s.length        // 3  （主碼 1 + IVS 2）
s.charAt(0)     // "少"         index 0
s.charAt(1)     // high surrogate  index 1  ┐ IVS
s.charAt(2)     // low surrogate   index 2  ┘
```

***

在 Unicode 編碼系統中，Surrogate Pair（代理對） 是 UTF-16 用來表示「增補平面字元」（Supplementary Characters）的一種機制。

**由於 UTF-16 最初設計時僅使用 16 位元（2 個位元組），這只能表示 $2^{16} = 65,536$ 個字元，也就是所謂的 基本多語言平面 (BMP, Basic Multilingual Plane)**。但隨著 Unicode 收錄的字元（如罕用漢字、表情符號 Emoji）**超過這個範圍，就必須使用「代理對」來擴充**。


* **1 . 運作原理一個 Surrogate Pair 由兩個 16 位元的程式碼單元（Code Units）組成，總共佔用 32 位元：**

**高位代理 (High Surrogate): 範圍從 U+D800 到 U+DBFF。**

**低位代理 (Low Surrogate): 範圍從 U+DC00 到 U+DFFF。**

**這兩個範圍在 Unicode 中是被保留的，不會分配給任何單一字元，因此當程式解析到這類數值時，就知道它必須與下一個單元組合才能解碼出正確的字元。**


### 開發中常見的坑

在使用 Vue 或 JavaScript 進行開發（特別是處理像是「𠮷」這種罕用字或 Emoji）時，需要注意以下幾點：

* **長度判斷：**

在 JavaScript 中，"𠮷".length 會回傳 2 而非 1，因為 .length 計算的是 UTF-16 的程式碼單元數量。

* **字串切割：**

如果直接用 substring 或 slice 剛好切在代理對中間，會產生亂碼（不完整的代理字元）。

* **解決方案：**

**現代開發建議使用 迭代器 (Iterator) 或 展開運算子，例如 [..."𠮷"].length 會正確得到 1。**

* **為什麼這很重要？**

在處理像是 Bopomofo IVS（注音符號與變體選擇符） 或是複雜的字型編碼時，IVS 的序列往往會緊跟在基本字元之後。如果這些字元落在了增補平面，正確識別代理對是確保字型渲染（如源流注音明體）與文字處理邏輯（如刪除、選取）不崩潰的關鍵。