**code point = Unicode 中一個字元的編號（同時也是那個字元的抽象定義）**

```
"少\u{E0100}"
```

👉 你在處理的其實是：

```
2 個 code points
1 個顯示字
多個 UTF-16 units
```
👉 所以：

```
❌ .length 不可靠
❌ substring 可能切壞
✅ 要用 grapheme-aware 處理
```

* **為什麼叫「抽象（abstract）」？**

因為 code point 只代表「概念上的字元」，不包含任何實際長相或呈現方式。

🎯 先看一個核心分層（很重要）

Unicode 把「一個字」拆成三層：

```
code point（抽象字元）
↓
glyph（字型圖形）
↓
rendered text（畫面顯示）
```

* 所以「抽象」到底在抽什麼？

| 被抽掉的      | 說明                                   |
| --------- | ------------------------------------ |
| 字型        | 不論使用哪一種 font（只是載體，不影響語意本身）           |
| 風格        | 粗 / 細 / 圓 / 方等視覺表現層的差異               |
| Rendering | 由 OS / GPU / browser 負責的繪製方式（不影響字本質） |
| 變體        | IVS / ligature / GSUB 等字形替換機制        |

**叫「抽象」是因為 code point 只定義「是什麼字」，不定義「長什麼樣」**