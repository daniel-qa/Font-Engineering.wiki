* [字嗨網](https://buttaiwan.github.io/bpmfvs/)

* [IVS (Ideographic Variation Sequence) + 特殊字型](https://github.com/daniel-qa/Font-Engineering/wiki/IVS-(Ideographic-Variation-Sequence)---%E7%89%B9%E6%AE%8A%E5%AD%97%E5%9E%8B)

* [源明流體](https://github.com/daniel-qa/Font-Engineering/wiki/%E6%BA%90%E6%98%8E%E6%B5%81%E9%AB%94)

* [Font 概念](https://github.com/daniel-qa/Font-Engineering/wiki/Font-%E6%A6%82%E5%BF%B5)

### 多音字 annotation 系統
```
輸入文字
↓
偵測多音字
↓
查詞典（產生候選注音）
↓
使用者選擇
↓
寫入 annotation
↓
render（ruby / 字體顯示）
```

**範例**

輸入：
```
銀行
```
系統解析：
```
{
  "word": "行",
  "candidates": ["ㄏㄤˊ", "ㄒㄧㄥˊ"]
}
```
UI 讓使用者選：

```
行
  ㄏㄤˊ（銀行）
  ㄒㄧㄥˊ（行走）
```
使用者選：

```
👉 ㄏㄤˊ
```

儲存結果：

```
{
  "text": "銀行",
  "annotations": [
    { "index": 1, "zhuyin": "ㄏㄤˊ" }
  ]
}
```

🎯 最後 render

```
<ruby>銀<rt>ㄧㄣˊ</rt></ruby>
<ruby>行<rt>ㄏㄤˊ</rt></ruby>
```
🧠 為什麼這一步一定要「使用者選」？

因為：

❌ 自動判斷一定有錯

```
NLP 不穩
語境歧義（特別是教材、考題）
✔ 人工選的優點
100% 正確（符合教育部標準）
```

### 源明流體

源明流體這類字體只做：
```
Unicode字 → glyph（字形）
```
例如：

```
「行」→ 一個字形圖案
「銀」→ 一個字形圖案
```
👉 完全沒有「ㄏㄤˊ / ㄒㄧㄥˊ」這種資訊

### 多音字儲存

教育部體系的儲存方式（核心概念）

本質其實是：

```
文字 + 注音 = 結構化資料
```

而不是：

純文字（再靠字體猜）

### 多音字選取概念

👉 字體 ≠ 語意判斷

👉 多音字選擇一定在「字體之前」就決定好

