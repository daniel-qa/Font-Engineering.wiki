**Weight class 業界標準，定義在 OpenType / TrueType 規格裡。**

由 **Microsoft + Adobe** 制定，寫在 **OpenType spec** 的 OS/2 table 中：

* **Font Weight 縮寫**

| 檔名縮寫 | Weight Class 數值 | 名稱        | 說明           |
|----------|------------------|-------------|----------------|
| EL       | 200              | ExtraLight  | 很細       |
| L        | 300              | Light       | 偏細         |
| R        | 400              | Regular     | 一般字重（預設） |
| M        | 500              | Medium      | 中等       |
| SB       | 600              | SemiBold    | 微粗           |
| B        | 700              | Bold        | 粗體           |
| H        | 800              | Heavy       | 特粗           |

* **Font Weight 數值**

| 數值 | 名稱        | 說明           |
|------|-------------|----------------|
| 100  | Thin        | 極細           |
| 200  | ExtraLight  | 非常細         |
| 300  | Light       | 細             |
| 400  | Regular     | 一般（預設）   |
| 500  | Medium      | 中等           |
| 600  | SemiBold    | 微粗           |
| 700  | Bold        | 粗體           |
| 800  | ExtraBold   | 很粗           |
| 900  | Black/Heavy | 極粗           |

### Width class

同樣也是 **OpenType** 規格定義的，OS/2 table 裡的 **usWidthClass**：同樣也是 **OpenType** 規格定義的，OS/2 table 裡的 **usWidthClass**：

| 數值 | 名稱               | 相對寬度   | 說明               |
|------|--------------------|------------|--------------------|
| 1    | Ultra-Condensed    | 50%        | 極度壓縮字寬       |
| 2    | Extra-Condensed    | 62.5%      | 非常壓縮           |
| 3    | Condensed          | 75%        | 壓縮字寬           |
| 4    | Semi-Condensed     | 87.5%      | 微壓縮             |
| 5    | Medium (Normal)    | 100%       | 標準字寬（預設）   |
| 6    | Semi-Expanded      | 112.5%     | 微展開             |
| 7    | Expanded           | 125%       | 展開字寬           |
| 8    | Extra-Expanded     | 150%       | 大幅展開           |
| 9    | Ultra-Expanded     | 200%       | 極度展開           |