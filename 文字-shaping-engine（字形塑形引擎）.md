文字 shaping engine（字形塑形引擎）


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