* **WOFF與其他字型比較**

| 格式    | 用途        | 壓縮       | 網頁適合度     |
| ----- | --------- | -------- | --------- |
| TTF   | 傳統桌面字型    | ❌ 幾乎沒有   | ❌         |
| OTF   | 專業排版      | ❌ / 中等   | ⚠️ 可用但不理想 |
| WOFF  | Web 第一代壓縮 | ✔        | ✔         |
| WOFF2 | 現代 Web 標準 | ✔✔（最強壓縮） | ⭐⭐⭐⭐⭐     |

**Web開放字體格式**（Web Open Font Format，簡稱 **WOFF**）是一種網頁所採用的[字體](https://zh.wikipedia.org/wiki/%E5%AD%97%E9%AB%94)格式標準。此字體格式發展於2009年，[[3]](https://zh.wikipedia.org/zh-tw/Web%E9%96%8B%E6%94%BE%E5%AD%97%E5%9E%8B%E6%A0%BC%E5%BC%8F#cite_note-spec-3)由[全球資訊網協會](https://zh.wikipedia.org/wiki/%E4%B8%87%E7%BB%B4%E7%BD%91%E8%81%94%E7%9B%9F)的Web字體工作小組標準化，現在已經是[推薦標準](https://zh.wikipedia.org/wiki/W3C%E6%8E%A8%E8%8D%90%E6%A0%87%E5%87%86)。[[4]](https://zh.wikipedia.org/zh-tw/Web%E9%96%8B%E6%94%BE%E5%AD%97%E5%9E%8B%E6%A0%BC%E5%BC%8F#cite_note-charter-4)此字體格式不但能夠有效利用壓縮來減少檔案大小，並且不包含加密也不受DRM（[數位著作權管理](https://zh.wikipedia.org/wiki/%E6%95%B8%E4%BD%8D%E8%91%97%E4%BD%9C%E6%AC%8A%E7%AE%A1%E7%90%86)）限制。


* **正確做法（Web Font 標準策略）**

✔ 優先順序應該是：
```
WOFF2 → WOFF → TTF / OTF（備援）
```
🧩 建議寫法（Production grade）

```
@font-face {
  font-family: "BpmfGenRyuMin";

  src:
    url("/fonts/BpmfGenRyuMin-R.woff2") format("woff2"),
    url("/fonts/BpmfGenRyuMin-R.woff") format("woff"),
    url("/fonts/BpmfGenRyuMin-R.ttf") format("truetype");

  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

🚀 為什麼 WOFF2 是主力？

✔ 1. 體積最小

比 TTF / OTF 少 30%～70%

✔ 2. 載入最快

專為 Web 設計（不是桌面轉過來的）

✔ 3. 現代瀏覽器全面支援

Chrome / Edge / Firefox / Safari 都 OK