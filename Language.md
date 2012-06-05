Wiki: [[Home]] | [[Language]] | [Change Log](https://github.com/Mottie/tablesorter/wiki/Change) | [Change summary](https://github.com/Mottie/tablesorter/wiki/Summary)

Languages: <a href="#polish">Polish</a>

## Language Character Equivalents

When sorting languages, accented or other special characters may not sort properly within the table. So by using the [`sortLocaleCompare`](http://mottie.github.com/tablesorter/docs/#sortlocalecompare) option the equivalent character can be assigned and thus correct the sorting issue. See the [main document demo](http://mottie.github.com/tablesorter/docs/example-locale-sort.html) on how to apply the code provided below - essentially, add this code before initializing the table.

Please help contribute information to this page!

Note: If you would like to contribute but you are having trouble figuring out the unicode value (e.g. `\u0105`) for a character, the easiest solution I've found would be to use Google's closure compiler.

* Go to the [Google closure compiler](http://closure-compiler.appspot.com/home) site
* Hit the reset link
* Enter the following, replacing the characters as needed:

        a = "ą"

  You will end up with a result of

        a="\u0105";

* Copy and paste the code into the object

Thanks!

### **<a name="polish">Polish</a>**

From [this StackOverflow question](http://stackoverflow.com/questions/10798081/jquery-tablesorter-plugin-sort-just-one-way/10823199), so thanks to [skowron-line](http://stackoverflow.com/users/725400/skowron-line) for sharing this data.

```javascript
$.extend( $.tablesorter.characterEquivalents, {
    "a" : "\u0105", // ą
    "A" : "\u0104", // Ą
    "c" : "\u0107", // ć
    "C" : "\u0106", // Ć
    "e" : "\u0119", // ę
    "E" : "\u0118", // Ę
    "l" : "\u0142", // ł
    "L" : "\u0141", // Ł
    "n" : "\u0144", // ń
    "N" : "\u0143", // Ń
    "o" : "\u00f3", // ó
    "O" : "\u00d3", // Ó
    "s" : "\u015b", // ś
    "S" : "\u015a", // Ś
    "z" : "\u017a\u017c", // źż
    "Z" : "\u0179\u017b" // ŹŻ
});
```
