核心技術：IVS (Ideographic Variation Sequence) + 特殊字型


css
```
@font-face { 
  font-family: ZY; 
  src: url('BpmfZihiKaiStd-Regular.ttf'); 
}
```
原理
不使用 <ruby> 標籤

使用特殊字型（BpmfZihiKaiStd-Regular.ttf）

透過 Unicode IVS 變體選擇器來顯示不同的注音版本

範例

```
<!-- 普通的「和」字 -->
<span>和</span>
 
<!-- 帶注音的「和」字（使用 IVS） -->
<span>和&​#xfe01;</span>  <!-- 顯示「和」+ 注音 ㄏㄜˊ -->
<span>和&​#xfe02;</span>  <!-- 顯示「和」+ 注音 ㄏㄢˋ -->
```
優點

```
✅ 注音直接內嵌在字型中，不需要 HTML 結構 ✅ 排版完美，注音位置由字型設計師精確控制 ✅ 支援橫排和直排 ✅ 複製貼上時保留注音資訊（透過 IVS 碼）
```

缺點

```
❌ 需要特殊字型（使用者必須載入字型檔） ❌ 字型檔案較大（包含所有注音變體） ❌ 只支援字型中預設的注音組合 ❌ 無法動態修改注音（必須重新選擇 IVS 變體）
```

* **Unicode IVS 變體選擇器**