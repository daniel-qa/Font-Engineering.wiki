1. 技術層面：是正規的 ✅

ButTaiwan 用的是：

```
IVS (Ideographic Variation Sequence)
```
這是 Unicode 官方正式機制。

也就是：

```
漢字 + Variation Selector
```
例如：

```
少 + U+E01E1
```
這種寫法本身完全合法。

Unicode 本來就允許：

```
字體變體

地區字形

特殊 glyph

異體字

使用 IVS。
```
所以：

**「用 IVS 做字形變體」**

是正規作法。

2. 但「注音 mapping」不是官方標準 ⚠️

問題在這：

**Unicode 沒規定：**

**VS34 一定代表第二讀音**

**也沒規定：**

**「少 + VS35」一定是 ㄕㄠˋ**

這部分是：

**字型作者自己定義**

所以：

技術合法

機制正規

mapping 非官方

很像這種概念

Unicode 提供：

「你可以建立變體」


但沒有規定：

「變體內容一定是什麼」

真正官方的 IVS 長這樣

Unicode 有正式登錄：

**IVD (Ideographic Variation Database)**

例如：

```
Adobe-Japan1
Hanyo-Denshi
Moji_Joho
```

這些是：

Unicode Consortium 正式註冊

的 IVS 集合。


ButTaiwan 目前比較像：

```
「自行定義但遵守 Unicode 規則」
```
而不是：

Unicode 官方登錄的 IVD 集合

**但它其實已經比 PUA 正規很多**

因為它：

沒有：
```
亂占 Private Use Area
```
而是：

```
使用 Unicode 正式 variation selector
```

這是很大的差別。


| 層級              | 是否正規    |
| --------------- | ------- |
| 使用 IVS 機制       | ✅ 正規    |
| Unicode 編碼合法    | ✅ 正規    |
| OpenType / GSUB | ✅ 正規    |
| 注音 mapping      | ⚠️ 民間規格 |
| Unicode 官方注音標準  | ❌ 尚不存在  |


