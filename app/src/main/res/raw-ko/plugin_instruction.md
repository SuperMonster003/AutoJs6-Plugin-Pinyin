Pinyin 플러그인은 AutoJs6 스크립트에 오프라인 중국어 병음 변환을 제공합니다. 스크립트는 전역 모듈 `pinyin` 을 통해 중국어를 성조 부호, 숫자 성조, 첫 글자 등 여러 스타일의 병음으로 변환하며, 다음자, 단어 분할, 성씨 모드와 지명 모드를 지원합니다. 정렬, 검색, 첫 글자 색인에 유용합니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인이 활성화되어 있는지 확인합니다.
2. 스크립트에서 `console.log(pinyin.simple("拼音"))` 을 실행합니다. `pinyin` 이 출력되면 플러그인을 사용할 수 있습니다. 다른 사용법은 아래를 참고하세요.

### 스크립트에서 사용하기

`pinyin.convert` 는 글자마다 후보 발음을 묶은 2차원 배열을, `pinyin.simple` 은 이어 붙인 문자열을 반환합니다:

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

`heteronym: true` 를 전달하면 다음자의 모든 발음을 얻을 수 있습니다. 결과의 `compact()` 메서드는 각 글자의 후보를 모든 발음 조합으로 펼칩니다:

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

병음 순으로 정렬하려면 `pinyin.compare` 를 비교 함수로 전달합니다:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- `style` 옵션은 병음 스타일을 정합니다. 예를 들어 `TONE` (zhōng, 기본값), `TONE2` (zhong1), `NORMAL` (zhong), `FIRST_LETTER` (z) 등이 있습니다.
- `mode` 옵션으로 성씨 모드 (`SURNAME`) 또는 지명 모드 (`PLACE_NAME`) 로 전환할 수 있습니다. `segment: true` 는 단어를 분할한 뒤 변환하여 어구에 따라 다음자의 발음을 정하는 데 도움이 됩니다.
- `customDictionary` 옵션은 한 번의 호출에서만 글자나 어구의 발음을 덮어쓰며, 플러그인 사전에는 기록하지 않습니다.
- Node.js 에서는 `require('autojs6:pinyin')` 로 불러오고, Bun 에서는 `host.pinyin` 을 사용합니다. 메서드는 같으며 모두 Promise 를 반환합니다.

### 요구 사항

- Android 7.0 이상, AutoJs6 6.8.0 이상.
- 변환은 기기에서 오프라인으로 이루어지며 네트워크나 추가 권한이 필요하지 않습니다.

### 자주 묻는 질문

**`pinyin` 호출 시 예외가 발생하는 이유**

AutoJs6 가 사용할 수 있는 Pinyin 플러그인을 찾지 못하면 호출 시 예외가 발생합니다. 대개 이 플러그인이 플러그인 센터에서 꺼져 있거나 버전이 AutoJs6 와 호환되지 않는 경우입니다. 플러그인 센터에서 이 플러그인을 활성화하거나 업데이트한 뒤 스크립트를 다시 실행하세요.

**Pinyin4j 플러그인과의 차이**

두 플러그인은 서로 독립적이며 함께 설치할 수 있습니다. 이 플러그인은 `pinyin` 모듈을 제공하여 글자별 후보 발음을 반환하고 단어 분할, 성씨 모드, 지명 모드를 지원합니다. Pinyin4j 플러그인은 `pinyin4j` 모듈을 제공하여 병음 문자열을 반환하고 웨이드-자일스 등 여러 로마자 표기 체계를 지원합니다.

모든 메서드와 옵션은 [AutoJs6 문서 > 병음](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin) 을, 기타 정보는 [프로젝트 홈페이지](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin) 를 참고하세요.
