**Ambiguous Width 是 Unicode 的 East Asian Width（東亞字元寬度）分類之一，簡稱 A。**

它表示**某些字元的顯示寬度並沒有固定為半形或全形，而是會依照顯示環境、字型或排版設定而有所不同**


* **1. 寬度特性**

| 類型 | 英文名稱 | 顯示寬度 |
| --- | --- | --- |
| 窄字 | Narrow (Na) | 通常 1 格 |
| 寬字 | Wide (W) | 通常 2 格 |
| 全形 | Fullwidth (F) | 2 格 |
| 半形 | Halfwidth (H) | 1 格 |
| 模糊寬度 | Ambiguous (A) | 可能 1 格或 2 格 |
| 中性 | Neutral (N) | 沒有特定東亞寬度 |


* **2. 常見範例**

| Unicode | 字元 | East Asian Width | 說明 |
| --- | --- | --- | --- |
| U+0027 | `'` | Narrow (Na) | 半形直撇號 |
| U+2019 | `’` | Ambiguous (A) | 右單引號，模糊寬度 |
| U+002C | `,` | Narrow (Na) | 半形逗號 |
| U+FF0C | `，` | Fullwidth (F) | 全形逗號 |
