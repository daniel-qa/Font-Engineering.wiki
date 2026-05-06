
* 命名規則 

**IVS 的 Variation Selectors Supplement 從 VS17 開始：**

| 名稱  | Code Point | 計算方式 |
|------|-----------|---------|
| VS17 | **U+E0100**   | 第一個 IVS |
| VS18 | U+E0101   | 0xE0100 + (18 - 17) |
| ...  | ...       | ... |
| **VS225** | **U+E01E0**   | 0xE0100 + (225 - 17) = 0xE01E0 |
| VS226| U+E01E1   | 0xE0100 + (226 - 17) = 0xE01E1 |
| VS256| U+E01EF   | 0xE0100 + (256 - 17) = 0xE01EF |

源流明體，用的是 **E01E0**，是 VS225 

* **Unicode 的 Variation Selectors 分兩段：**

| 段落                           | Code Point              | 編號            | 說明               |
|------------------------------|------------------------|-----------------|--------------------|
| Variation Selectors          | U+FE00 ~ U+FE0F        | VS1 ~ VS16      | 一般變體選擇子     |
| Variation Selectors Supplement | **U+E0100 ~ U+E01EF**      | VS17 ~ VS256    | **IVS 使用這段**       |


* **平面的概念**

U+E0100 在 第 14 補充平面（Plane 14，Supplementary Special-purpose Plane），這跟 VS 編號無關。

**平面只是 Unicode 碼位空間的分區。**