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