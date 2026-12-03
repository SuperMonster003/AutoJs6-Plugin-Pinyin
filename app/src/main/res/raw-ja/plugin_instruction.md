Pinyin プラグインは AutoJs6 のスクリプトにオフラインの中国語ピンイン変換を提供します. スクリプトはグローバルモジュール `pinyin` を通じて, 中国語を声調記号付き, 数字声調, 頭文字などのスタイルのピンインに変換でき, 多音字, 単語分割, 姓氏モードと地名モードにも対応します. ソート, 検索, 頭文字インデックスに役立ちます.

### はじめに

1. AutoJs6 のプラグインセンターで本プラグインが有効になっていることを確認します.
2. スクリプトで `console.log(pinyin.simple("拼音"))` を実行し, `pinyin` と出力されればプラグインを使用できます. その他の書き方は以下を参照してください.

### スクリプトでの使い方

`pinyin.convert` は文字ごとに読みの候補をまとめた 2 次元配列を, `pinyin.simple` は連結した文字列を返します:

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

`heteronym: true` を渡すと多音字のすべての読みを取得できます. 結果の `compact()` メソッドは各文字の候補をすべての読みの組み合わせに展開します:

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

ピンイン順に並べ替えるには, `pinyin.compare` を比較関数として渡します:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- `style` オプションはピンインのスタイルを決めます. 例えば `TONE` (zhōng, 既定), `TONE2` (zhong1), `NORMAL` (zhong), `FIRST_LETTER` (z) などです.
- `mode` オプションで姓氏モード (`SURNAME`) または地名モード (`PLACE_NAME`) に切り替えられます. `segment: true` は単語分割してから変換し, 語句に応じて多音字の読みを決めるのに役立ちます.
- `customDictionary` オプションは 1 回の呼び出しに限って文字や語句の読みを上書きし, プラグインの辞書には書き込みません.
- Node.js では `require('autojs6:pinyin')` で読み込み, Bun では `host.pinyin` を使います. メソッドは同じで, いずれも Promise を返します.

### 動作要件

- Android 7.0 以降, AutoJs6 6.8.0 以降.
- 変換は端末上でオフラインで行われ, ネットワークや追加の権限は不要です.

### よくある質問

**`pinyin` の呼び出しで例外が発生する理由**

AutoJs6 が使用可能な Pinyin プラグインを見つけられないと, 呼び出しは例外を投げます. 多くの場合, 本プラグインがプラグインセンターでオフになっているか, バージョンが AutoJs6 と互換性がありません. プラグインセンターで本プラグインを有効にするか更新してから, スクリプトを再実行してください.

**Pinyin4j プラグインとの違い**

両者は独立しており, 同時にインストールできます. 本プラグインは `pinyin` モジュールを提供し, 文字ごとの読みの候補を返し, 単語分割, 姓氏モード, 地名モードに対応します. Pinyin4j プラグインは `pinyin4j` モジュールを提供し, ピンインの文字列を返し, ウェード式など複数のローマ字表記体系に対応します.

すべてのメソッドとオプションは [AutoJs6 ドキュメント > ピンイン](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin) を, その他の情報は [プロジェクトホームページ](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin) を参照してください.
