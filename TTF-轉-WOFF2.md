
[**使用 woff2_compress 轉 WOFF2**](https://github.com/daniel-qa/Font-Engineering/wiki/%E4%BD%BF%E7%94%A8-woff2_compress-%E8%BD%89-WOFF2)

***

**源流明體 → WOFF2 ，是正確做法（Web 必做）**

但重點是：

```
❗ 不只是「轉」，還要「確保不破字型結構」
```

🚀 正確轉換方式（推薦順序）

🥇 方法 1：woff2_compress（最穩）

```
woff2_compress 源流明體.ttf
```

👉 會產出：

```
源流明體.woff2
```

✔ 優點：

```
官方工具
不會亂改字型結構
最穩定（production standard）
```

🥈 方法 2：fonttools（更專業）

```
pyftsubset 源流明體.ttf \
  --flavor=woff2 \
  --output-file=源流明體.woff2
```

👉 適合：

想控制字集（subset）
做 CI pipeline


* **注音字體，需要保留 OpenType tables**

源流明體這類字型通常有：

```
GSUB（字形替換）
GPOS（字距）
```

👉 刪掉會「排版變怪」

3️⃣ 不要只留 WOFF2（要 fallback）

```
@font-face {
  font-family: "源流明體";
  src:
    url("/fonts/源流明體.woff2") format("woff2"),
    url("/fonts/源流明體.woff") format("woff"),
    url("/fonts/源流明體.ttf") format("truetype");
  font-display: swap;
}
```
🧠 工程建議（給你這種 editor）

你在做：

```
WangEditor
中文 + 注音
UI rendering
```

👉 字型是「UX 核心」

✔ 建議 pipeline

```
TTF / OTF（源流明體）
   ↓
woff2_compress（本機 / CI）
   ↓
WOFF2（主）
WOFF（備）
   ↓
public/fonts
```

🎯 一句話收斂

**👉 源流明體轉 WOFF2 是標準做法，但一定要用本機工具，避免線上 subset 壞掉字**