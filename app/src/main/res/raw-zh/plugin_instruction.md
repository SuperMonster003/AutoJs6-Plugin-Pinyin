Pinyin 插件为 AutoJs6 脚本提供离线的汉语拼音转换. 脚本通过全局模块 `pinyin` 把中文转换为带声调, 数字声调或首字母等风格的拼音, 并支持多音字, 分词, 姓氏与地名模式, 适用于排序, 检索与首字母索引.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 在脚本中运行 `console.log(pinyin.simple("拼音"))`, 输出 `pinyin` 即表示插件已可使用. 更多写法见下文.

### 在脚本中使用

`pinyin.convert` 返回二维数组, 每个字对应一组候选读音; `pinyin.simple` 返回拼接后的字符串:

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

传入 `heteronym: true` 可取得多音字的全部读音, 结果的 `compact()` 方法把各字的候选展开为全部读音组合:

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

按拼音排序时, 把 `pinyin.compare` 作为比较函数:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- `style` 选项决定拼音风格, 例如 `TONE` (zhōng, 默认), `TONE2` (zhong1), `NORMAL` (zhong) 与 `FIRST_LETTER` (z) 等.
- `mode` 选项可切换为姓氏模式 (`SURNAME`) 或地名模式 (`PLACE_NAME`); `segment: true` 先分词再转换, 有助于按词组确定多音字的读音.
- `customDictionary` 选项为单次调用覆盖字或词组的读音, 不会写入插件词典.
- Node.js 中使用 `require('autojs6:pinyin')` 加载, Bun 中通过 `host.pinyin` 使用, 方法相同, 均返回 Promise.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 转换在本机离线完成, 不需要网络与额外权限.

### 常见问题

**调用 `pinyin` 时抛出异常的原因**

AutoJs6 找不到可用的 Pinyin 插件时调用会抛出异常, 通常是本插件在插件中心被关闭, 或版本与 AutoJs6 不兼容. 在插件中心启用或更新本插件后重新运行脚本即可.

**与 Pinyin4j 插件的区别**

两者相互独立, 可以同时安装. 本插件提供 `pinyin` 模块, 返回逐字的候选读音, 支持分词与姓氏, 地名模式; Pinyin4j 插件提供 `pinyin4j` 模块, 返回拼音字符串, 并支持威妥玛等多种罗马化体系.

完整的方法与选项见 [AutoJs6 文档 > 拼音](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin), 其他信息见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin).
