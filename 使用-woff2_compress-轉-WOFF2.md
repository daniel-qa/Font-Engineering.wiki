**woff2_compress  Google 提供的 WOFF2 官方轉檔工具**

用途只有一個：

🔥 **把 TTF / OTF → WOFF2（Web 最佳格式）**


* **Linux（Ubuntu / Debian）**

```
sudo apt install woff2
```

* 指令

```
woff2_compress 源流明體.ttf
```

📦 會輸出：

```
源流明體.woff2
```

***

* **使用 WOFF2**

```
/* 注音字型 */
@font-face {
    font-family: 'BpmfGenRyuMin';
    src: url('/fonts/BpmfGenRyuMin-R.woff2') format('woff2'),
         url('/fonts/BpmfGenRyuMin-R.ttf') format('truetype');
    font-weight: normal;
    font-style: normal;
    font-display: swap; /* 字型載入時先顯示系統字型，避免文字閃爍 */
}
```
```
/* 注音字型樣式 */
.zhuyin-font,
.zhuyin-font * {
    font-family: 'BpmfGenRyuMin', "Microsoft JhengHei", "微軟正黑體", sans-serif !important;
}
```


瀏覽器會這樣選：

```
1. 先試 WOFF2
   ✔ 支援 → 用它（結束）

2. 不支援 WOFF2
   → 改用 TTF
```

👉 只會用一個，不會兩個都載

⚡ 一句話理解

👉 WOFF2 = 快、輕、現代（主力）

👉 TTF = 保底、兼容（備援）