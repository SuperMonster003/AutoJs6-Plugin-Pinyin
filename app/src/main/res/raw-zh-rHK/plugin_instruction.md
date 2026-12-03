Pinyin 插件為 AutoJs6 腳本提供離線的漢語拼音轉換. 腳本透過全局模組 `pinyin` 把中文轉換為帶聲調, 數字聲調或首字母等風格的拼音, 並支援多音字, 分詞, 姓氏與地名模式, 適用於排序, 檢索與首字母索引.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 在腳本中運行 `console.log(pinyin.simple("拼音"))`, 輸出 `pinyin` 即表示插件已可使用. 更多寫法見下文.

### 在腳本中使用

`pinyin.convert` 返回二維數組, 每個字對應一組候選讀音; `pinyin.simple` 返回拼接後的字串:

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

按拼音排序時, 把 `pinyin.compare` 作為比較函數:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- `style` 選項決定拼音風格, 例如 `TONE` (zhōng, 默認), `TONE2` (zhong1), `NORMAL` (zhong) 與 `FIRST_LETTER` (z) 等.
- `mode` 選項可切換為姓氏模式 (`SURNAME`) 或地名模式 (`PLACE_NAME`); `segment: true` 先分詞再轉換, 有助於按詞組確定多音字的讀音.
- `customDictionary` 選項為單次調用覆蓋字或詞組的讀音, 不會寫入插件詞典.
- Node.js 中使用 `require('autojs6:pinyin')` 載入, Bun 中透過 `host.pinyin` 使用, 方法相同, 均返回 Promise.

### 運行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 轉換在本機離線完成, 不需要網絡與額外權限.

### 常見問題

**調用 `pinyin` 時拋出異常的原因**

AutoJs6 找不到可用的 Pinyin 插件時調用會拋出異常, 通常是本插件在插件中心被關閉, 或版本與 AutoJs6 不兼容. 在插件中心啟用或更新本插件後重新運行腳本即可.

**與 Pinyin4j 插件的區別**

兩者相互獨立, 可以同時安裝. 本插件提供 `pinyin` 模組, 返回逐字的候選讀音, 支援分詞與姓氏, 地名模式; Pinyin4j 插件提供 `pinyin4j` 模組, 返回拼音字串, 並支援威妥瑪等多種羅馬化體系.

完整的方法與選項見 [AutoJs6 文檔 > 拼音](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin), 其他資訊見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin).
