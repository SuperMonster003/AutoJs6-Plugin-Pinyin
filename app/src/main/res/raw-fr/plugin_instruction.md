Le plugin Pinyin apporte aux scripts AutoJs6 la conversion hors ligne du chinois en pinyin. Via le module global `pinyin`, les scripts convertissent du texte chinois en pinyin avec accents de ton, tons numériques, initiales ou d'autres styles, avec prise en charge des caractères polyphones, de la segmentation en mots et des modes nom de famille et toponyme. Il sert au tri, à la recherche et à l'indexation par initiale.

### Prise en main

1. Vérifiez que ce plugin est activé dans le Centre des plugins d'AutoJs6.
2. Exécutez `console.log(pinyin.simple("拼音"))` dans un script. La sortie `pinyin` indique que le plugin est prêt. D'autres exemples suivent.

### Utilisation dans les scripts

`pinyin.convert` renvoie un tableau à deux dimensions contenant un groupe de lectures candidates par caractère; `pinyin.simple` renvoie une chaîne concaténée:

```js
console.log(pinyin.convert("中心"));                     // [["zhōng"], ["xīn"]]
console.log(pinyin.convert("中心", { style: "TONE2" })); // [["zhong1"], ["xin1"]]
console.log(pinyin.simple("拼音插件"));                  // "pinyinchajian"
console.log(pinyin.simple("拼音插件", true));            // "pin1yin1cha1jian4"
```

Passez `heteronym: true` pour obtenir toutes les lectures des caractères polyphones. La méthode `compact()` du résultat déploie les candidats de chaque caractère en toutes les combinaisons de lectures:

```js
let result = pinyin.convert("重庆", { heteronym: true });
console.log(result);
console.log(result.compact());
```

Pour trier selon le pinyin, passez `pinyin.compare` comme fonction de comparaison:

```js
let names = ["张三", "李四", "王五"];
names.sort(pinyin.compare);
console.log(names);
```

- L'option `style` fixe le style de pinyin, par exemple `TONE` (zhōng, par défaut), `TONE2` (zhong1), `NORMAL` (zhong) et `FIRST_LETTER` (z).
- L'option `mode` passe au mode nom de famille (`SURNAME`) ou toponyme (`PLACE_NAME`); `segment: true` segmente le texte avant la conversion, ce qui aide à choisir la lecture des polyphones selon le mot.
- L'option `customDictionary` remplace la lecture de caractères ou de mots pour un seul appel, sans l'écrire dans le dictionnaire du plugin.
- Dans Node.js, chargez le module avec `require('autojs6:pinyin')`; dans Bun, utilisez `host.pinyin`. Les méthodes sont les mêmes et renvoient toutes une Promise.

### Prérequis

- Android 7.0 ou version ultérieure, AutoJs6 6.8.0 ou version ultérieure.
- La conversion s'effectue hors ligne sur l'appareil, sans réseau ni autorisation supplémentaire.

### Questions fréquentes

**Raisons pour lesquelles un appel à `pinyin` lève une exception**

Un appel lève une exception lorsque AutoJs6 ne trouve aucun plugin Pinyin utilisable, le plus souvent parce que ce plugin est désactivé dans le Centre des plugins ou que sa version n'est pas compatible avec AutoJs6. Activez ou mettez à jour ce plugin dans le Centre des plugins, puis relancez le script.

**Différences avec le plugin Pinyin4j**

Les deux plugins sont indépendants et peuvent être installés ensemble. Ce plugin fournit le module `pinyin`, renvoie les lectures candidates caractère par caractère et prend en charge la segmentation ainsi que les modes nom de famille et toponyme; le plugin Pinyin4j fournit le module `pinyin4j`, renvoie des chaînes de pinyin et prend en charge plusieurs systèmes de romanisation comme le Wade-Giles.

Toutes les méthodes et options sont décrites dans [Documentation AutoJs6 > Pinyin](https://supermonster003.github.io/AutoJs6-Documentation/#/pinyin); les autres informations se trouvent sur la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-Pinyin).
