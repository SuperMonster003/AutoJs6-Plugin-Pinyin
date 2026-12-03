El plugin Pinyin ofrece a los scripts de AutoJs6 la conversión sin conexión de chino a pinyin. Mediante el módulo global `pinyin`, los scripts convierten texto chino en pinyin con marcas de tono, tonos numéricos, iniciales u otros estilos, con soporte para caracteres polifónicos, segmentación de palabras y los modos de apellidos y topónimos. Resulta útil para ordenar, buscar e indexar por inicial.

### Primeros pasos

1. Compruebe que este plugin está activado en el Centro de plugins de AutoJs6.
2. Ejecute `console.log(pinyin.simple("拼音"))` en un script. Una salida `pinyin` indica que el plugin está listo. Más ejemplos a continuación.

### Uso en scripts

`pinyin.convert` devuelve un arreglo bidimensional con un grupo de lecturas candidatas por carácter; `pinyin.simple` devuelve una cadena unida:

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

Pase `heteronym: true` para obtener todas las lecturas de los caracteres polifónicos. El método `compact()` del resultado despliega los candidatos de cada carácter en todas las combinaciones de lecturas:

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

Para ordenar por pinyin, pase `pinyin.compare` como función de comparación:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- La opción `style` define el estilo de pinyin, por ejemplo `TONE` (zhōng, predeterminado), `TONE2` (zhong1), `NORMAL` (zhong) y `FIRST_LETTER` (z).
- La opción `mode` cambia al modo de apellidos (`SURNAME`) o de topónimos (`PLACE_NAME`); `segment: true` segmenta el texto antes de convertirlo, lo que ayuda a elegir la lectura de los polifónicos según la palabra.
- La opción `customDictionary` sustituye la lectura de caracteres o palabras en una sola llamada, sin escribirla en el diccionario del plugin.
- En Node.js, cárguelo con `require('autojs6:pinyin')`; en Bun, use `host.pinyin`. Los métodos son los mismos y todos devuelven una Promise.

### Requisitos

- Android 7.0 o posterior, AutoJs6 6.8.0 o posterior.
- La conversión se realiza sin conexión en el dispositivo y no requiere red ni permisos adicionales.

### Preguntas frecuentes

**Motivos por los que una llamada a `pinyin` lanza una excepción**

Una llamada lanza una excepción cuando AutoJs6 no encuentra ningún plugin Pinyin utilizable, normalmente porque este plugin está desactivado en el Centro de plugins o su versión no es compatible con AutoJs6. Active o actualice este plugin en el Centro de plugins y vuelva a ejecutar el script.

**Diferencias con el plugin Pinyin4j**

Los dos plugins son independientes y pueden instalarse a la vez. Este plugin ofrece el módulo `pinyin`, devuelve las lecturas candidatas de cada carácter y admite la segmentación y los modos de apellidos y topónimos; el plugin Pinyin4j ofrece el módulo `pinyin4j`, devuelve cadenas de pinyin y admite varios sistemas de romanización como Wade-Giles.

Consulte [Documentación de AutoJs6 > Pinyin](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin) para todos los métodos y opciones, y la [página del proyecto](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin) para más información.
