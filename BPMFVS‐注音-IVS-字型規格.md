https://github.com/ButTaiwan/bpmfvs


* **源流明體的IVS 規則**

**IVS 由 U+E01E0 開始**

| Selector | Glyph        | 對應             |
| -------- | ------------ | -------------- |
| 無        | 預設           | 第一讀音（ㄕㄠˇ）      |
| U+E01E0  | uni5C11.ss00 | 第一讀音（ㄕㄠˇ，明確指定） |
| U+E01E1  | uni5C11.ss01 | 第二讀音（ㄕㄠˋ）      |


裡面的 README 會說明 IVS selector 的範圍和對應規則。讓我直接抓來看：Searched the webSearched the web有官方文件，來自 GitHub 專案 ButTaiwan/bpmfvs。

官方規格說明如下：

這個規格借用 IVS 技術，在漢字後方加上「異體字選擇子」來選擇不同的讀音。例如「會」字本身顯示預設第一讀音「ㄏㄨㄟˋ」，當後方跟著 U+E01E1 時顯示第二讀音「ㄎㄨㄞˋ」，跟著 U+E01E2 時顯示第三讀音「ㄏㄨㄟˇ」，以此類推。 GitHub

另外，U+E01E0 這個異體，可顯示為不帶注音符號（只有國字部分）。 

所以官方規格是：

Selector對應U+E01E0不帶注音（純國字）U+E01E1第二讀音U+E01E2第三讀音無 selector第一讀音（預設）


***

### BPMFVS(Bopomofo IVS Font Specification, 注音 IVS 字型規格）

**BPMFVS**

它的重點不是 App，而是「讓注音可以在字型層級正確顯示破音、多音與變體字形」的一套標準 + 字型家族。

🧠 BPMFVS 是什麼

1️⃣ 核心概念

BPMFVS 是由台灣開發者 But Ko（ButTaiwan）主導的開源字型專案，主要解決：

👉 「注音標在中文字上，但同一個字有多種讀音（破音字）」怎麼顯示？


傳統做法很痛：

```
要做很多字型檔（A注音版 / B注音版 / C注音版）
切換字型才能換讀音
很難維護
```
BPMFVS 改成：

```
✔ 用 Unicode IVS（Ideographic Variation Sequence）
✔ 在「同一個字」後面加變體選擇符
✔ 直接控制顯示哪個注音
```

2️⃣ 技術核心：IVS（變體選擇符）

例如：

```
U+548C + U+FE01
```

意思是：

```
U+548C = 「和」

U+FE01 = 第 1 種變體（VS1）
```

👉 字型會依這個「組合」顯示不同注音或字形

這就是 BPMFVS 的關鍵技術。