English | [日本語](README_jp.md)

# 雛形 (a template engine for Suru)

A Jinja2-like template engine for [Suru (「する」)](https://github.com/suru-lang/suru), a programming language in Japanese. It is written entirely in Suru and needs no C library. It reads a template string, fills in values, and returns the text, for example the HTML pages of a Web app made with [suru-lang/http](https://github.com/suru-lang/http).

The first plan is [#1](https://github.com/suru-lang/template/issues/1) and the next is [#5](https://github.com/suru-lang/template/issues/5). This version has everything in both plans: substitution, comments, loops, conditions, expressions, filters, files with inheritance and include, auto-escaping, whitespace control, names set inside templates, macros, line trimming and template names from values.

## Installing

In a [kumu](https://github.com/suru-lang/suru#building-projects-kumu) project:

```sh
kumu 追加 github.com/suru-lang/template
```

Suru 0.13.0 or later is needed (lists of one are written with `だけ`). Version 0.3.0 and later load 「十進」, so they need the version of Suru after 0.14.0.

## Usage

```
「JSON」 を 読み込んで 使う
「雛形」 を 読み込んで 使う

挨拶表示する とは 手順
  値 とは 「{"客": {"名前": "花子"}, "品々": [{"名前": "りんご", "値段": 120}, {"名前": "みかん", "値段": 80}]}」 を JSON読取した 結果
  雛 とは 「{{ 客 の 名前 }}さん、いらっしゃいませ。今日のおすすめは{{ 品々 の 1番目 の 名前 }}({{ 品々.1.値段 }}円)です。」
  r とは 雛 を 値 で 雛形描画する
  もし r が
    s の 成功 ならば s を 表示する
    e の 失敗 ならば 「描画できません: 」 + e を 表示する

挨拶表示する
```

This prints 「花子さん、いらっしゃいませ。今日のおすすめはりんご(120円)です。」. The example is [例/挨拶.suru](例/挨拶.suru). With `「雛形」 を 読み込む`, write the prefix, as in `雛形内の雛形描画する`.

| Call | Result |
|---|---|
| `t を 値 で 雛形描画する` | the template string `t` with the values of `値` (a `JSON物`) filled in: `（文字列 と 文字列） の 成否` |
| `t を 雛形解析する` | read the template once: `（雛形 と 文字列） の 成否` |
| `g を 値 で 雛形適用する` | fill values into a template already read (to render the same one many times): `（文字列 と 文字列） の 成否` |
| `t を 値 で 設定 に 雛形設定描画する` ・ `g を 値 で 設定 に 雛形設定適用する` | the same with a setting (`雛形既定設定` and what is added to it) |
| `設定 に 名前 と 関数 を 雛形濾過追加する` | a setting with your own filter added (see below) |
| `名前 を 値 で 雛形読込描画する` ・ `名前 を 値 で 設定 に 雛形設定読込描画する` | read the file and render it (an action giving `（文字列 と 文字列） の 成否`); files named by inheritance and include are read from the same folder |
| `設定 に 場所 を 雛形場所設定する` | a setting whose files are read from the folder 場所 |
| `設定 に 名前 と 文字列 を 雛形部品追加する` | a setting with a template that inheritance and include can use by its name |
| `設定 に 真 を 雛形逃避設定する` | a setting that HTML-escapes `{{ }}` in every template (`偽`: in none) |
| `設定 に 真 を 雛形行整設定する` | a setting that removes the newline after `{% %}` and `{# #}`, and the spaces before them at the start of a line |
| `t を 設定 で 雛形設定解析する` | read the template once with the setting (for `雛形行整設定する`) |

Templates:

| Written | Meaning |
|---|---|
| `{{ 題 }}` | the value of the name 題 |
| `{{ 客 の 名前 }}` ・ `{{ 客.名前 }}` | the field 名前 of 客 |
| `{{ 品々 の 2番目 }}` ・ `{{ 品々 の 2 }}` ・ `{{ 品々.2 }}` | the second element of 品々 (positions start at 1) |
| `{{ 「文字」 }}` ・ `{{ 3 }}` | a string or a number as is |
| `{# … #}` | a comment (writes nothing) |
| `{% 品々 の それぞれ を 品 として %}` … `{% 以上 %}` | repeat for each element of 品々 (`{% for 品 in 品々 %}` … `{% endfor %}`) |
| `{% 値段表 の それぞれ を 名 と 値 として %}` | repeat for each name and value of an object (`{% for 名, 値 in 値段表 %}`) |
| `{% 空なら %}` | inside a loop: what to write when there is nothing to repeat (`{% else %}`) |
| `{{ 繰り返し の 番号 }}` | inside a loop: the loop values (see Decisions) |
| `{% もし 在庫 > 0 ならば %}` … `{% そうでなく もし 予約可 ならば %}` … `{% そうでなければ %}` … `{% 以上 %}` | conditions (`{% if 在庫 > 0 %}` … `{% elif 予約可 %}` … `{% else %}` … `{% endif %}`) |
| `{{ 値段 * 2 + 1 }}` ・ `{{ 名 + 「さん」 }}` | expressions (see Decisions) |
| `{{ 名 を 空白除去して 大文字にする }}` ・ `{{ 名 \| trim \| upper }}` | filters (below) |
| `{% 合計 とは 値段 * 2 %}` | give a value a name for the rest of the block (`{% set 合計 = 値段 * 2 %}`) |
| `{% 名 を 値 で 入力欄する とは %}` … `{% 以上 %}` | a macro (`{% macro 入力欄(名, 値) %}` … `{% endmacro %}`) |
| `{{ 「x」 を 「y」 で 入力欄する }}` ・ `{{ 線引する }}` | call a macro (`{{ 入力欄('x', 'y') }}` ・ `{{ 線引() }}`) |
| `{% 「部品.html」 を 取り込む %}` | use the macros of 部品.html (`{% import "部品.html" %}`) |
| `{% 「土台.html」 を 継承する %}` | write 土台.html with this template's blocks (`{% extends "土台.html" %}`) |
| `{% 区画 本文 %}` … `{% 以上 %}` | a block that a child template can replace (`{% block 本文 %}` … `{% endblock %}`) |
| `{{ 親区画 }}` | inside a block: the parent's content of the same block (`{{ super() }}`) |
| `{% 「頭.html」 を 挿入する %}` | write 頭.html here with the same names (`{% include "頭.html" %}`) |
| `{% 頁型 を 継承する %}` ・ `{% 品 を 挿入する %}` | the name of the template can be any expression giving a string |
| `{%- … -%}` ・ `{{- … -}}` ・ `{#- … -#}` | remove the spaces and newlines before or after, on the side of the `-` |
| `{%+ … +%}` | with `雛形行整設定する`: keep the spaces before or the newline after, on the side of the `+` |

Filters (each can be written the Suru way or the Jinja way):

| Suru | Jinja | Result |
|---|---|---|
| `x を 大文字にする` ・ `小文字にする` | `x \| upper` ・ `lower` | upper or lower case |
| `x を 空白除去する` | `x \| trim` | without spaces at both ends |
| `x を 長さにする` | `x \| length` (`count`) | the length of a string, list or object |
| `xs を 「、」 で 結合する` | `xs \| join("、")` | the elements joined |
| `s を 「,」 で 分割する` | `s \| split(",")` | a list of strings |
| `s を 「a」 から 「b」 へ 置換する` | `s \| replace("a", "b")` | 「a」 replaced by 「b」 |
| `x を 「なし」 で 既定にする` | `x \| default("なし")` (`d`) | 「なし」 if x is missing or `無` |
| `x を 逃避する` | `x \| escape` (`e`) | HTML-escaped (`& < > " '`) |
| `xs を 整列する` ・ `逆順にする` | `xs \| sort` ・ `reverse` | sorted (numbers only or strings only), reversed |
| `xs を 先頭にする` ・ `最後にする` | `xs \| first` ・ `last` | the first or last element (`無` if empty) |
| `x を 数値にする` ・ `整数にする` ・ `切捨する` | `x \| float` ・ `int` | a number (from a number or a string) |
| `x を 四捨五入する` | `x \| round` ・ `round(2)` | rounded (to 2 decimal places) |
| `x を 桁区切する` | | 「1,234,567」 |
| `x を 文字列化する` ・ `JSON文字列にする` | `x \| string` ・ `tojson` | as written by `{{ }}`, or as JSON |
| `x を 生にする` | `x \| safe` | written as is even where `{{ }}` is escaped |

Inheritance with files: a page `頁.html` that uses `土台.html`.

```
{# 土台.html #}
<title>{% 区画 題 %}八百屋{% 以上 %}</title>
<main>{% 区画 本文 %}{% 以上 %}</main>

{# 頁.html #}
{% 「土台.html」 を 継承する %}
{% 区画 題 %}品書き - {{ 親区画 }}{% 以上 %}
{% 区画 本文 %}{% 品々 の それぞれ を 品 として %}<p>{{ 品 }}</p>{% 以上 %}{% 以上 %}
```

```
「JSON」 を 読み込んで 使う
「雛形」 を 読み込んで 使う

頁表示する とは 手順
  設定 とは 雛形既定設定 に 「画面」 を 雛形場所設定する
  値 とは 「{"品々": ["りんご", "みかん"]}」 を JSON読取した 結果
  r とは 「頁.html」 を 値 で 設定 に 雛形設定読込描画した 結果
  r を 表示する

頁表示する
```

With [suru-lang/http](https://github.com/suru-lang/http) (add both with `kumu 追加`), a server answers with the page above. 「<b>ぶどう</b>」 is written escaped because the template is `.html`.

```
「JSON」 を 読み込んで 使う
「HTTP」 を 読み込む
「雛形」 を 読み込んで 使う

設定 とは 雛形既定設定 に 「画面」 を 雛形場所設定する

要求 を 案内する とは 手順
  値 とは 「{"品々": ["りんご", "みかん", "<b>ぶどう</b>"]}」 を JSON読取した 結果
  r とは 「頁.html」 を 値 で 設定 に 雛形設定読込描画した 結果
  もし r が
    s の 成功 ならば s を HTTP内のHTML応答して 結果にする
    e の 失敗 ならば 500 で e を HTTP内の状態応答して 結果にする

8080 を 案内すること で HTTP内の動作待受する
```

Your own filters are added to a setting:

```
「JSON」 を 読み込んで 使う
「雛形」 を 読み込んで 使う

JSON の リスト を 二倍濾過する は （JSON と 文字列） の 成否
xs を 二倍濾過する とは
  もし xs の 先頭 が
    （n の JSON数） ならば （（n * 2） の JSON数） の 成功
    そうでなければ 「数ではありません」 の 失敗

二倍表示する とは 手順
  設定 とは 雛形既定設定 に 「二倍する」 と 二倍濾過すること を 雛形濾過追加する
  値 とは 「{"数": 21}」 を JSON読取した 結果
  （「{{ 数 を 二倍する }}・{{ 数 | 二倍する }}です」 を 値 で 設定 に 雛形設定描画する） を 表示する

二倍表示する
```

## Decisions

1. **Delimiters are Jinja's.** `{{ … }}` writes a value, `{% … %}` is a command and `{# … #}` a comment. Keywords inside will be Japanese, with Jinja's English keywords as aliases (`{% 品々 の それぞれ を 品 として %}` and `{% for 品 in 品々 %}`).
2. **Values are the standard `JSON`.** The values to fill in are a `JSON物` of `lib/JSON.suru`, so data read from JSON files or received over HTTP can be passed as they are. Its items are the names usable in the template.
3. **Rendering is a pure function giving 成否.** When a template can't be read or a value is missing, the result is a `失敗` with the line, like 「2行目: 「客」に「年」がありません」 ("line 2: 客 has no 年"). Use `した 中身` to pass the failure on.
4. **Missing names are errors.** Unlike Jinja, which writes nothing for an undefined name, a missing name or field is an error, so typos are found. Optional values will be written with a default filter.
5. **How values are written.** Strings as they are, numbers as `文字列化する` writes them (`120`, `80.5`), `真` / `偽` for true and false, nothing for `JSON無`, and lists and objects as one-line JSON.
6. **「の」 and 「.」 are the same.** `客 の 名前` follows Suru's way of reading fields, and `客.名前` Jinja's. A number or 「N番目」 after them is a position, counted from 1 as in Suru's standard library.
7. **Closers inside strings don't count.** In `{{ 「}}」 }}`, the 「}}」 inside 「」 is part of the string. 「」 inside strings nest, as in Suru.

8. **Loops read like Suru.** `{% 品々 の それぞれ を 品 として %}` uses Suru's `の それぞれ`, and `{% for 品 in 品々 %}` is the same. A loop ends with `{% 以上 %}` (also `{% 以上です %}` and `{% endfor %}`). The names given are seen only inside the loop and hide the same names outside it.
9. **Objects are repeated in written order.** With two names (`名 と 値 として`, `for 名, 値 in …`), they are the name and the value of each item; with one name, the name only, as in Jinja. A list takes one name.
10. **Loop values.** Inside a loop, `繰り返し` (also `loop`) has `番号` (from 1), `長さ`, `最初である`, `最後である` and `残数` (how many remain), and Jinja's `index`, `index0`, `length`, `first`, `last` and `revindex`. In nested loops it is the innermost loop's.
11. **The empty case.** `{% 空なら %}` (or `{% else %}`) inside a loop starts what is written when the list or object is empty.

12. **Conditions read like Suru.** `{% もし 条件 ならば %}`, `{% そうでなく もし 条件 ならば %}` and `{% そうでなければ %}` are Suru's words, and `if`, `elif` and `else` are the same. They end with `{% 以上 %}` (also `{% endif %}`).
13. **What is true is Jinja's.** `無`, `偽`, `0`, 「」, empty lists and empty objects are false; everything else is true.
14. **Missing names are 無 in conditions.** Inside a condition, a missing name, field or position is `無` instead of an error, so `{% もし 客.住所 ならば %}` checks whether there is one. Outside conditions they stay errors.
15. **Expressions.** In order from the weakest: `または` / `or`; `かつ` / `and`; `not x` and `x でない`; comparisons `=` `==` `が` `≠` `!=` `<` `>` `<=` `>=` `≦` `≧` (one per expression); `+` `-`; `*` `/` `%`; the sign `-`. Parentheses `( )` and `（ ）` group. `+` adds numbers and joins strings; `<` and the like compare numbers with numbers and strings with strings; other mixes are errors. `真`, `偽`, `空` (an empty list) and `無` (also `true`, `false`, `null`, `none`) are values.

16. **Filters are called like Suru functions.** `{{ s を 「a」 から 「b」 へ 置換して 大文字にする }}` gives the value with を, the arguments with particles in any order, and chains with して, as in Suru. A call is the weakest part of an expression, so `{{ 「ab」 + 名 を 空白除去する }}` trims the joined string. Jinja's `|` binds tightly as in Jinja, so `{{ 品々 | length > 2 }}` compares the length. Jinja's filter names become the Suru names.
17. **`既定にする` sees missing names.** The value given to `既定にする` / `default` is read as in a condition, so a missing name or field becomes the default instead of an error.
18. **Your own filters are Suru functions.** A filter added with `雛形濾過追加する` receives the list of the value and the arguments (in the order で, から, へ, に, より, or as written after `|`) and gives `値 の 成功` or `理由 の 失敗`; a failure becomes an error with the line. Its name must end with する to be called the Suru way; any name works after `|`.
19. **Strings in Jinja quotes.** Besides 「…」, `"…"` and `'…'` can be written in templates, for writing Jinja's way.

20. **Files are read before rendering.** `雛形設定読込描画する` reads the file, then the files named in its `継承する` and `挿入する` (and theirs), from the folder of the setting, and then renders. Names written as strings (「土台.html」) are known before rendering; for names from values, see Template names from values below. A missing file is a `失敗` such as 「「無い.html」というテンプレートのファイル(画面/無い.html)を読めません」.
21. **Inheritance is Jinja's.** A template with `継承する` writes its parent, with its blocks replacing the parent's blocks of the same names; what it writes outside blocks is not written. Parents can inherit again, and `{{ 親区画 }}` writes the next parent's content. Without inheritance, a block writes its own content.
22. **Include sees the same names.** An included template is rendered with the names at that place (inside a loop, the loop's names too). Its blocks are its own.
23. **Errors name the template.** An error in a template given by name begins with its name, like 「「土台.html」の3行目: …」. A template that inherits or includes itself, directly or not, is an error 「…の継承か挿入が輪になっています」.
24. **Templates can also be given as strings.** `雛形部品追加する` adds a template by name to the setting, so inheritance and include also work with `雛形設定描画する` and in tests, without files.

25. **HTML templates escape by themselves.** In a template whose name ends with `.html`, `.htm` or `.xml` (letter case aside), `{{ }}` writes values HTML-escaped (`& < > " '`), so values from people can't add tags. Templates given as strings without a name, and others such as `.txt`, write values as they are. `雛形逃避設定する` with `真` escapes in every template, and with `偽` in none.
26. **`生にする` marks a value as safe.** `生にする` / `safe` gives a value written as is. `逃避する` / `escape` gives an escaped value that is also marked, so it is not escaped twice. Other filters take the string and give an ordinary value again.

27. **Whitespace control is Jinja's.** A `-` just inside a delimiter (`{%-`, `-%}`, `{{-`, `-}}`, `{#-`, `-#}`) removes the spaces, tabs and newlines of the text on that side. `{{ -x }}`, with a space before `-`, is a negative number as before.

28. **Names are set the Suru way.** `{% 合計 とは 値段 * 2 %}` is a Suru definition, and `{% set 合計 = 値段 * 2 %}` is the same. The name is seen from there to the end of the block it is in (the template, a loop's body, a branch or a 区画), and hides the same name outside. Unlike Jinja, a name set in a branch of `もし` is not seen after `{% 以上 %}`; set it before the branch instead. A name used before it is set is an error, as other missing names.

29. **Macros are written like Suru functions.** `{% 名 を 値 で 入力欄する とは %}` … `{% 以上 %}` defines a macro the way Suru defines a function, and it is called like a filter: `{{ 「x」 を 「y」 で 入力欄する }}`. The values are matched to the names by particle, so the order of the arguments doesn't matter. A macro with no arguments is `{% 線引する とは %}` and is called by its name alone, `{{ 線引する }}`, so a bare name ending with する is a call, not a value. Jinja's `{% macro 入力欄(名, 値) %}` is the same, called with `{{ 入力欄('x', 'y') }}` and the values in written order. The number of values must match.
30. **Macros see their arguments and the names where they were defined.** Like a name set with `とは`, a macro can be used from there to the end of its block, and also inside itself, so it can call itself. Its body sees its arguments and the names at the place it was defined, not the names where it is called. What it writes is safe: it is escaped inside the body, not again.
31. **`取り込む` takes all macros of a template.** `{% 「部品.html」 を 取り込む %}` (`{% import "部品.html" %}`) makes the macros at the top level of 部品.html usable from there, without writing anything of 部品.html. Unlike Jinja's `import … as`, there is no name before the macros. The file is read before rendering, like the ones for inheritance and include.

32. **Line trimming is Jinja's `trim_blocks` and `lstrip_blocks` together.** With `雛形行整設定する` and `真`, the newline just after `{% %}` or `{# #}` is removed, and so are the spaces and tabs between the start of the line and the command, so commands on their own lines leave no empty lines. `{{ }}` is not changed. `{%+` keeps the spaces before and `+%}` keeps the newline after. It is off by default. The trimming happens when a template is read, so `雛形設定描画する`, `雛形設定読込描画する` and templates used by inheritance, include and `取り込む` use the setting, while `雛形解析する` doesn't; use `雛形設定解析する` to read a template once with it.

33. **Template names from values.** `継承する`, `挿入する` and `取り込む` (and `extends`, `include`, `import`) take an expression, like `{% 頁型 を 継承する %}` or `{% 「部品/」 + 種類 + 「.html」 を 挿入する %}`; it must give a string. Names set with `とは` and macros at the top level before `継承する` can be used in its name. With files, `雛形設定読込描画する` reads the names written as strings first; when a name from a value is not read yet, it reads that file and renders again, so only the files used are read.

34. **Text is read in pieces, not one character at a time.** The template is split at each `{`, and the text between is kept whole; only the commands are read character by character. Large templates use little memory: 125 KB of text renders with about 60 MB, where it ran out of memory before. `例/大きさ.suru` renders a template of about 58,000 characters with 900 commands in about 5 seconds with `suru`, 2 of them for starting.

35. **Decimals keep their digits.** A `JSON十進` value (from `JSON十進解析する`, or a `十進` field of 「十進」 made into JSON) is written with its digits, so `{{ 単価 }}` writes 「1234.50」 and an amount of 18 digits is not rounded. `+`, `-`, `*` and comparisons of two decimals, or of a decimal and a number, are exact (the number becomes a decimal with its shortest digits, so `{{ 単価 * 数量 }}` is 「3703.50」); `/` and `%` give a number. `=` and `≠` compare values, so 1234.50 equals 1234.5. `四捨五入する` (`round`) keeps a decimal, `桁区切する` writes all its digits, and a decimal is false only when it is zero. `数値にする` and `整数にする` make it a number.

## API documentation

The API documentation is made from the comments in `雛形.suru`: the head comment of the file and the comment right above each public definition, written in English. It is published at https://suru-lang-template.readthedocs.io/en/latest/.

```sh
kumu 文書                                                            # writes docs/api/雛形.md
pip install -r docs/requirements.txt && sphinx-build docs docs/_build   # HTML in docs/_build
```

`docs/` and `.readthedocs.yaml` were written by `kumu 文書 --雛形` (Suru 0.11.0 or later). On every build, Read the Docs downloads kumu 0.13.0, runs `kumu 文書 --出力 docs/api` and then Sphinx, so the generated pages are not committed. The editor hover shows the same descriptions.

## Tests

```sh
kumu 試験
kumu 点検
```

## Future work

- Make the interpreter start faster: `suru` spends about 2 seconds checking the types of this library before running (compiled programs don't)
- Fewer steps for each command in the interpreter (about 2 ms each now)

## License

[MIT](LICENSE)
