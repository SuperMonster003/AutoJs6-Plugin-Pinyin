The Pinyin plugin gives AutoJs6 scripts offline Chinese-to-Pinyin conversion. Through the global module `pinyin`, scripts convert Chinese text into Pinyin with tone marks, tone numbers, initial letters and other styles, with support for heteronyms, word segmentation and surname and place-name modes. It is useful for sorting, searching and initial-letter indexing.

### Getting started

1. Make sure this plugin is enabled in the AutoJs6 Plugin Center.
2. Run `console.log(pinyin.simple("拼音"))` in a script. An output of `pinyin` means the plugin is ready to use. More examples follow below.

### Using it in scripts

`pinyin.convert` returns a two-dimensional array with a group of candidate readings for each character; `pinyin.simple` returns a joined string:

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

Pass `heteronym: true` to get every reading of heteronyms. The `compact()` method of the result expands the candidates of all characters into every reading combination:

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

To sort by Pinyin, pass `pinyin.compare` as the comparison function:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- The `style` option sets the Pinyin style, such as `TONE` (zhōng, default), `TONE2` (zhong1), `NORMAL` (zhong) and `FIRST_LETTER` (z).
- The `mode` option switches to surname mode (`SURNAME`) or place-name mode (`PLACE_NAME`); `segment: true` segments words before converting, which helps choose heteronym readings by phrase.
- The `customDictionary` option overrides the readings of characters or phrases for a single call and is not written to the plugin dictionary.
- In Node.js, load it with `require('autojs6:pinyin')`; in Bun, use `host.pinyin`. The methods are the same and all return a Promise.

### Requirements

- Android 7.0 or later, AutoJs6 6.8.0 or later.
- Conversion runs offline on the device and needs no network access or extra permissions.

### FAQ

**Why calls to `pinyin` throw an exception**

A call throws when AutoJs6 cannot find a usable Pinyin plugin, usually because this plugin is turned off in the Plugin Center or its version is not compatible with AutoJs6. Enable or update this plugin in the Plugin Center and run the script again.

**Differences from the Pinyin4j plugin**

The two plugins are independent and can be installed together. This plugin provides the `pinyin` module, returns candidate readings per character and supports word segmentation and surname and place-name modes; the Pinyin4j plugin provides the `pinyin4j` module, returns Pinyin strings and supports several romanization systems such as Wade-Giles.

See [AutoJs6 documentation > Pinyin](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin) for all methods and options, and the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin) for other information.
