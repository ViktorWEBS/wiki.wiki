**[HOME](https://github.com/ViktorWEBS/wiki/wiki)**

> Ця розмітка називається **Markdown** створив її UI-дизайнер Джон Грубер (John Gruber) у 2004 році. Він захотів швидко та зручно форматувати текст і придумав цю розмітку для форматування тексту.

# Span Elements:

* \*\* **текст** \*\* - **жирний текст (Bold)**
* \* **текст** \* або **\_ текст \_** або тег `<em></em>` _курсивний текст (italics)_
* \~~**text**~~ ~~перечёркнутый текст~~ 
* `<ins><\ins>` <ins>Підкреслений текст</ins>
* **\` текст\`** - `Code текст` або тег `<code></code>`
* \```текст\``` - **Code block** або тег `<pre></pre>`
* **<**br**>** - перехід на новий рядок
* **\\** - екранування символу (Приклад:<code>_c:\ffmpeg\\_</code> пишемо курсивом **_**c**:**\\**ffmpeg\\**\\_ ставимо в кінці два \ щоб він екранував \ а не _ )
* \# - Заголовок h1 (решітка з пробілом)
* \## - Заголовок h2 (дві решітки з пробілом)
* \### - Заголовок h3 (три решітки з пробілом)
* \<!-- --> Comments <!-- This content will not appear in the rendered Markdown -->
* --- або *** або `<hr>` горизонтальна лінія
* `<sup></sup>` текст написаний <sup>вверху</sup>
* `<sub></sub>` текст написаний <sub>внизу</sub>

---

<blockquote>

Можна не екранувати, а огорнути в тег `<p></p>`
<p>---</p>
</blockquote>

> Після будь-якого тега треба ставити пустий рядок за допомогою **Enter** і тоді писати wiki розмітку, або можна далі писати тегами, а не wiki розміткою
> Теги можна ставити один біля одного, перед тегом можна не ставити пустий рядок.

>Абзац пишеться через **Enter**

> У розділі Pages показується ім'я wiki сторінок які ми створили, тобто `internal-ref`. 

---

<details><summary><b><em>Цитата курсивом</em></b></summary>

# Цитата курсивом
**за допомогою тегу `<em></em>` або `_нижнього підкреслення_`**
| \<em>bar bar текст\</em> | <em>bar bar текст</em>|
| --- | ---|
|\_текст\_|_Рядкові елементи, тобто елементи в рядку_|

</details>
<details><summary><b>Links</b></summary>
<br>

> _Markdown has two types of links: **inline** and **reference**_

<details><summary><em>Inline link</em></summary>

Код | Приклад
--- | ---
`https://ffmpeg.org/` | https://ffmpeg.org/
`[GitHub](https://github.com/)` | [GitHub](https://github.com/)
`<a href="https://github.com/">лінк</a>` | <a href="https://github.com/">лінк</a>
`<a href="https://..."><img src="https://...svg" width="50px" title="титр"></a>`| <a href="https://github.com" title="титр"><img src="https://myoctocat.com/assets/images/base-octocat.svg" width="50px"></a>

### fragment

| Код | Приклад | |
| -- | -- | -- |
| `[Якір](#fragment)` | `[Якір](#span-elements)` | [Якір](#span-elements) |
| `[link](http://example.com#fragment)` | | [link](http://example.com#fragment) |

### title
<table>
<tr><td>

```
[лінк з title]: https://github.com
"title"
[лінк з title]
```
</td>
<td>

[лінк з title]: https://github.com
"title"
[лінк з title]
</td></tr>
</table>
</details>
<details><summary><em>Reference link</em></summary>
<blockquote><b>reference link</b> - це Title wiki сторінки (ім'я wiki сторінки) - діє лише в одному репозиторії і лише у wiki сторінках, а на головній сторінці в _md файлі_ треба писати повний адрес сторінки <b><code>[Github ffmpeg](https://github.com/ViktorWEBS/wiki/wiki/wiki-github/)</code></b>.</blockquote>

`[[my internal link|internal-ref]]` >>> `[[Моя назва внутрішного лінку|Ім'я wiki сторінки (Title)]]`

**Приклад**
Код | Результат
| -- | -- |
| `[[Моя назва\|wiki github]]` | [[Моя назва\|wiki github]] |

**Або просто назва сторінки, і назва сторінки буде внутрішнім лінком:**
Код | Результат
-- | --
`[[wiki github]]` | [[wiki github]]


### <b>Ньюанс по написанню reference link</b>
пробіл і тире однаково працюють, і великі та маленькі літери не має значення:
<table>
<tr><th>Код</th><th>Результат</th></tr>
<tr><td><code>[[Wiki Youtube|Wiki-Youtube]]</code></td><td>[[Wiki Youtube|Wiki-Youtube]]</td></tr>
<tr><td><code>[[Wiki Youtube]]</code></td><td>[[Wiki Youtube]]</td></tr>
</table>

### <b>_Sidebar</b>
**_Sidebar-wiki-силка** ссилається на *Sidebar*, який знаходиться збоку - це бокове меню. Щоб на *Sidebar* ссилатися у інших wiki сторінках, необхідно перейменувати **_Sidebar** з пробілом або без пробілу, наприклад **_Sidebar menu** або **_Sidebarmenu** (головне без мінуса, тому що мінус буде пробілом - це буде інша силка, тобто так: **_Sidebar-menu** не потрібно робити назву сайдбару), наприклад ми перейменували **_Sidebar** у **_Sidebar menu**, і у реферальній силці тепер ссилатися потрібно через `https`, та ставити мінус замість пробіла, тобто пробілом у назві <i>_Sidebar</i> це мінус у силці `https`. Назва wiki сторінки регістронезалежна, тобто **_Sidebar Menu** і **_Sidebar menu** однакові назви, і силки на них також регістро незалежні <code>../_sidebar-Menu/</code>, <code>../_Sidebar-Menu/</code>, <code>../_Sidebar-menu/</code> однакові силки.

Наприклад назва wiki сторінки: <b>*_Sidebar Menu*</b>
<table>
<tr><th>Код</th><th>Результат</th></tr>
<tr><td><code>[[Моя назва|https://github.com/ViktorWEBS/JavaScript/wiki/_Sidebar-Menu/]]</code></td><td>[[Моя назва|https://github.com/ViktorWEBS/JavaScript/wiki/_sidebar-Menu/]]</td></tr>
</table>
</details>
</details>
<details><summary><b>emoji</b></summary>

`:EMOJICODE:`
`:+1:` | :+1: | Ok
-- | -- | --
`:shipit:` | :shipit: | 
`:joy:` | :joy: | Смішно
`:tada:` | :tada: |
`:smile:` | :smile: |
`:smiley:` | :smiley: |
`:cry:` | :cry: |
`:wink:` | :wink: |

</details>
<details><summary><b>Backslash escapes (Екранування)</b></summary>
<br>

### Ігнорування розмітки Markdown
<pre>\!\"\#\$\%\&\'\(\)\*\+\,\-\.\/\:\;\<\=\>\?\@\[\\\]\^\_\`\{\|\}\~ </pre>
<pre> !&quot;#$%&amp;'()*+,-./:;&lt;=&gt;?@[\]^_`{|}~ </pre>
</details>





# Block Elements

<details><summary><b>blockquote</b></summary>

# blockquote (блочна цитата)
### 1. за допомогою `>`
<table><tr><td>> Текст</td><td>

> Блочна цитата

</td></tr></table>

### 2. за допомогою тега `<blockquote></blockquote>`
<blockquote>Блочна цитата<br>
може бути на декілька рядків
<details><summary>Collapsed section</summary>
Можна таким чином добавити Hider)))<br>
Так класно можна щось позначати в цитаті.
</details>
</blockquote>
</details>
<details>
<summary><b>List (Список)</b></summary>
<br>

> Після - або * обов'язково ставити пробіл тоді буде  працювати список
## Unordered list

<table>
<tr><td>* List<br>* List</td><td>

* List
* List

</td></tr>
<tr><td>- List<br>- List</td><td>

- List
- List

</td></tr>
</table>

## Ordered list
### 1. Ставлячи цифру, крапку і пробіл
1. fee
2. fie

### 2. за допомогою тегів `<ol><li></li></ol>`
<ol>
<li>foo</li>
<li>bar</li>
<li>bar</li>
<li>bar</li>
</ol>

### `<ol start="3">`
<ol start="3">
<li>ok</li>
<li>ok</li>
<li>ok</li>
</ol>

</details>
<details><summary><b>Список завдань [x]  [ ] </b></summary>
<br>

<blockquote>

1. Після - або * обов'язково ставити пробіл тоді буде  працювати список
2. В квадратних скобках обов'язково ставити пробіл або x.
3. Після квадратний скобок обов'язково ставити пробіл.
</blockquote>
<table><tr><td><pre>
- [x] bar
- [ ] foo
* [x] bar
* [ ] foo
</pre><pre>
- [x] foo
  - [ ] bar
  - [x] baz
- [ ] bim
</pre></td>
<td>

- [x] bar
- [ ] foo
* [x] bar
* [ ] foo
<br>

- [x] foo
  - [ ] bar
  - [x] baz
- [ ] bim
</td>
</tr></table>
</details>
<details><summary><b>Список відступів<b></summary>
<table><tr><td>
<pre>
- foo
  - bar
    - baz
      - boo
</pre>
<pre>
* вава
  * два пробіли
    * чотири пробіли
      * шість пробілів
</pre></td><td>

- foo
  - bar
    - baz
      - boo

* вава
  * два пробіли
    * чотири пробіли
      * шість пробілів
</td>
</tr></table>

![Приклад з нумерованим списком](https://docs.github.com/assets/cb-24122/mw-1000/images/help/writing/nested-list-alignment.webp)
![Приклда з нумерованим списком](https://docs.github.com/assets/cb-26191/mw-1000/images/help/writing/nested-list-example-1.webp)
</details>
<details><summary><b>Виноски</b></summary>

* **Виноски на вікі-сайтах не НЕ ПРАЦЮЮТЬ**
* Виноски пишуться в квадратних дужках у вигляді числа, перед яким ставиться символ «кришка»(^)
* У списку виносок після позначення виноски ставиться двокрапка:
<table><tr><td>
<pre>
Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].

[^1]: My reference.
[^2]: To add line breaks within a footnote, prefix new lines with 2 spaces.
  This is a second line.
</pre>
</td>
</pre>

</tr></table>
</details>

<details>
<summary><b>Collapsed section</b></summary>
<br>

>Робиться за допомогою тегів `<details><summary><b>Заголовок</b></summary> текст <details>`

## Приклад

<blockquote>
<details>

<summary>Tips for collapsed sections</summary>

### You can add a header

You can add text within a collapsed section. 

You can add an image or a code block, too.

```ruby
   puts "Hello World"
```

</details>
</blockquote>
</details>

<details><summary><b>Table</b></summary>
<br>
<b>Creating a table</b>

### 1.1 За допомогою `| -- | -- |`

<pre>
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
</pre>

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

### 1.2 Скорочена версія `-- | --`

<pre>
Strikethrough | ~~text~~
-- | --
</pre>

Strikethrough | ~~text~~
-- | --

### 1.3 Right | Center

<pre>

Right | Center
-: | :-:
Text | Text
Text | Text
</pre>

`-:` | `:-:`
-: | :-:
Текст з правої сторони | Текст по центру
Right | Center


### 2. За допомогою тегів `<table><tr><td></td><th></th></tr></table>`
<table>
<tr><td>hi</td><td>друга комірка</td></tr>
<tr><td>hi</td><td>друга комірка в другому рядку</td></tr>
<tr><th>by</th><td>друга комірка в третьому рядку</td></tr>
<tr><th>by</th><td>друга комірка в третьому рядку</td></tr>
</table>

### `<thead></thead>`
`<table><thead><tr><th></th></tr></thead><tr><td></td></tr><tr><th></th></tr></table>`
> `<thead>` працює лише з тегом `<th>`
<table><thead>
<tr><th>hi</th><th>друга комірка</th></tr>
<tr><th>hi</th><th>друга комірка в другому рядку</th></tr>
</thead>
<tr><th>by</th><td>друга комірка в третьому рядку</td></tr>
<tr><th>by</th><td>друга комірка в третьому рядку</td></tr>
</table>

### `<td align="center|left|right"></td>`
<table>
<tr><td>По замовчуванню</td><td>Right (з права)</td><td>Center (по центру)</td></tr>
<tr><td>hi</td><td align="right">hi</td><td align="center">hi</td></tr>
</table>

</details>
<details><summary><b>Highlighting code blocks</b></summary>
<table>
<tr>
<td><pre>
```javascript
КОД
```
</pre></td>
<td>

```javascript
function test() {
  console.log("notice the blank line before this function?");
}
```
</td>
</tr>
<tr>
<td><pre>
```ruby
КОД
```
</pre></td>
<td>

```ruby
   puts "Hello World"
```
</td>
</tr>
</table>
</details>
<details><summary><b>Images</b></summary>

> `![alternative text](https://)`

![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](https://myoctocat.com/assets/images/base-octocat.svg)

</details>
<details><summary><b>ТЕГИ</b></summary>

* Після тега треба ставити пустий рядок за допомогою **Enter** і тоді писати wiki розмітку
* Теги можна ставити один біля одного
* Перед тегом можна не ставити пустий рядок.

Теги | Позначення
--- | ---
`<code></code>` | строчний тег коду
`<pre></pre>` | блочний тег для коду
`<blockquote></blockquote>` | блочна цитата
`<em></em>` | цитата курсивом
`<hr>` | лінія
`<br>` | новий рядок
`<del></del>` | <del>перекреслений старий текст</del>
`<!-- Коментар -->` | <!-- Коментар --> *Коментар*

</details>
<details><summary><b>DIV</b></summary>

<DIV CLASS="foo">

*Markdown*

</DIV>
</details>
<details><summary><b>Де використовується Markdown</b></summary>
<br>

* **Текстові редактори:** [Sublime Text](https://www.sublimetext.com/), [Visual Studio Code](https://code.visualstudio.com/), [Atom](https://github.com/atom/atom/releases/tag/v1.60.0), [Notepad++](https://notepad-plus-plus.org/), [Vim](https://www.vim.org/), [Emacs](https://www.gnu.org/software/emacs/).
* **Онлайн-редактори:** [StackEdit](https://stackedit.io/), [Dillinger](https://dillinger.io/), [Typora](https://typora.io/), [MarkdownPad](http://markdownpad.com/), [Remarkable](https://remarkableapp.github.io/).
* **Конвертери:** [Pandoc](https://pandoc.org/), [MultiMarkdown](https://multimarkdown.com/), [CommonMark](https://commonmark.org/).
* **Платформи:** [GitHub](https://github.com/), [GitLab](https://about.gitlab.com/), [Bitbucket](https://bitbucket.org/product).
* **Системи керування контентом:** [WordPress](https://wordpress.com/), [Ghost](https://ghost.org/), [Drupal](https://www.drupal.org/).
</details>
<details><summary><b>Математичні вирази</b></summary>

## Inline
> <pre>This sentence uses `$` delimiters to show math inline:  $\sqrt{3x-1}+(1+x)^2$</pre>
> This sentence uses `$` delimiters to show math inline:  $\sqrt{3x-1}+(1+x)^2$

* **[Github](https://docs.github.com/ru/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)**

<table>
<tr><td><code>$5^2$</code></td><td>$5^2$</td></tr>
<tr><td><code>$\sqrt{3}$</code></td><td>$\sqrt{3}$</td></tr>
<tr><td><code>$\left( \right)$</code></td><td>$\left( \right)$</td></tr>
</table>

## Block

>Чтобы добавить математическое выражение в виде блока, запустите новую строку и разделите выражение двумя символами доллара **$$**.

>Также для отображения математического выражения в виде блока можно использовать синтаксис блока кода ```math. В этом синтаксисе не нужно использовать разделители $$.

<pre>
**Here is some math!**

```math
\sqrt{3}
```
</pre>