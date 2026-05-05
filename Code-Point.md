**code point = Unicode 中一個字元的編號（同時也是那個字元的抽象定義）**


"少\u{E0100}"

👉 你在處理的其實是：

```
2 個 code points
1 個顯示字
多個 UTF-16 units
```
👉 所以：

```
❌ .length 不可靠
❌ substring 可能切壞
✅ 要用 grapheme-aware 處理
```