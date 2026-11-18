{{ instruction_p_what }}

### {{ instruction_h3_start }}

{{ placeholder_instruction_start_steps }}

### {{ instruction_h3_script }}

{{ instruction_p_script }}

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

{{ instruction_p_script_heteronym }}

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

{{ instruction_p_script_sort }}

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

{{ placeholder_instruction_script_notes }}

### {{ instruction_h3_requirements }}

{{ placeholder_instruction_requirements }}

### {{ instruction_h3_faq }}

{{ placeholder_instruction_faq }}

{{ instruction_p_more }}
