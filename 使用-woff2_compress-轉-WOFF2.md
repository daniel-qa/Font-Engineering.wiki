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