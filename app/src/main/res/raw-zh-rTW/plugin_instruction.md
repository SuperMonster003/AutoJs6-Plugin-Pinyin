Pinyin 外掛為 AutoJs6 指令碼提供離線的漢語拼音轉換. 指令碼透過全域模組 `pinyin` 把中文轉換為帶聲調, 數字聲調或首字母等風格的拼音, 並支援多音字, 分詞, 姓氏與地名模式, 適用於排序, 檢索與首字母索引.

### 開始使用

1. 確認 AutoJs6 外掛中心裡本外掛已啟用.
2. 在指令碼中執行 `console.log(pinyin.simple("拼音"))`, 輸出 `pinyin` 即表示外掛已可使用. 更多寫法見下文.

### 在指令碼中使用

`pinyin.convert` 回傳二維陣列, 每個字對應一組候選讀音; `pinyin.simple` 回傳串接後的字串:

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

傳入 `heteronym: true` 可取得多音字的全部讀音, 結果的 `compact()` 方法把各字的候選展開為全部讀音組合:

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

依拼音排序時, 把 `pinyin.compare` 作為比較函式:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- `style` 選項決定拼音風格, 例如 `TONE` (zhōng, 預設), `TONE2` (zhong1), `NORMAL` (zhong) 與 `FIRST_LETTER` (z) 等.
- `mode` 選項可切換為姓氏模式 (`SURNAME`) 或地名模式 (`PLACE_NAME`); `segment: true` 先分詞再轉換, 有助於依詞組確定多音字的讀音.
- `customDictionary` 選項為單次呼叫覆寫字或詞組的讀音, 不會寫入外掛詞典.
- Node.js 中使用 `require('autojs6:pinyin')` 載入, Bun 中透過 `host.pinyin` 使用, 方法相同, 均回傳 Promise.

### 執行需求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 轉換在本機離線完成, 不需要網路與額外權限.

### 常見問題

**呼叫 `pinyin` 時拋出例外的原因**

AutoJs6 找不到可用的 Pinyin 外掛時呼叫會拋出例外, 通常是本外掛在外掛中心被關閉, 或版本與 AutoJs6 不相容. 在外掛中心啟用或更新本外掛後重新執行指令碼即可.

**與 Pinyin4j 外掛的差異**

兩者相互獨立, 可以同時安裝. 本外掛提供 `pinyin` 模組, 回傳逐字的候選讀音, 支援分詞與姓氏, 地名模式; Pinyin4j 外掛提供 `pinyin4j` 模組, 回傳拼音字串, 並支援威妥瑪等多種羅馬化系統.

完整的方法與選項見 [AutoJs6 文件 > 拼音](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin), 其他資訊見 [專案主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin).
