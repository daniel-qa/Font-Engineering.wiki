
**IVS 支援不是「字型問題」，是「引擎 + 字型 + 查表方式」一起決定的。**

就是一整個字型的 Solution 是否是完整的，正確的

| 引擎                     | IVS 支援        |
|------------------------|----------------|
| HarfBuzz               | ✅ 完整支援     |
| DirectWrite            | ✅ 支援         |
| Core Text              | ✅ 支援         |
| 舊版 WebView / Android | ⚠️ 可能不完整   |

***

文字 shaping engine（字形塑形引擎）

負責把：

**Unicode → glyph（字形）**

```
code point
↓
cmap（初步對應）
↓
👉 引擎（這裡）
   - 處理 IVS（字 + VS）
   - 套 GSUB（替換）
   - 套 GPOS（定位）
↓
glyph
↓
畫到螢幕
```

### 常見引擎（你實際會遇到的）

Windows

```
👉 DirectWrite
```
macOS / iOS

```
👉 Core Text
```
Linux / Web / Android（很多地方用）

```
👉 HarfBuzz
```

瀏覽器（實際上也是包這些）

```
👉 Chrome / Firefox / Safari
（底層還是用上面那些引擎）
```
🔥 引擎「支援 IVS」在幹嘛？

當看到：

```
漢字 + VS
```
引擎要做兩件事：

1️⃣ 認得這是 IVS（不是兩個字）

```
會 + VS → 一個單位
```

2️⃣ 去字型查 mapping

```
(會 + VS) → glyph_X
```

👉 **用的是 cmap format 14（IVS 專用）**

⚠️ 如果引擎不支援？

結果會變：

**會 + VS → 只顯示「會」**

👉 VS 被忽略（當空氣）

🎯 一句話

引擎 = 幫你「解讀字 + 規則 → 決定顯示哪個字形」的核心程式

🚀 用工程師比喻
Unicode = input
字型 = database
引擎 = query + logic

沒有引擎：

👉 你只有資料，沒有邏輯
👉 就不會「變形」