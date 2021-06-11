## [回主頁](https://github.com/nakirifumiya/wp109b/wiki/%E7%8E%8B%E6%BE%A4%E7%91%8B%E7%9A%84%E8%8B%A6%E7%97%9B%E4%B9%8B%E8%B7%AF)
---
## 第二周筆記pt.2
---
## Style

* color(顏色)

```html

<p style="color:red;">I am red</p>
<p style="color:blue;">I am blue</p>

```

 * font(字體)

```html
<h1 style="font-family:verdana;">This is a heading</h1>
<p style="font-family:courier;">This is a paragraph.</p>
```

 * font size(字體大小)

```html
<p style="font-size:50px;">I am big</p>
```
```html
<h1 style="font-size:300%;">This is a heading</h1>
<p style="font-size:160%;">This is a paragraph.</p>
```

 * Text Alignment(字體對齊的方向)

  預設為左，center為置中，right為向右對齊

```html
 <!DOCTYPE html>
<html>
<body>

<h1 style="text-align:center;">Centered Heading</h1>
<p style="text-align:right;">Centered paragraph.</p>

</body>
</html>
```

 * background-color(背景色)

  網頁底色:
```html
<body style="background-color:powderblue;">
```
  
  字體或單一元素底色:
```html
<h1 style="background-color:powderblue;">This is a heading</h1>
<p style="background-color:tomato;">This is a paragraph.</p>
```
---
## Formatting

```html
* <b> Bold text
* <strong> Important text
* <i> Italic text
* <em> Emphasized text
* <mark> Marked text
* <small> Smaller text
* <del> Deleted text
* <ins> Inserted text
* <sub> Subscript text
* <sup> Superscript text
```
呈現效果:
* <b> HI
* <strong> HI
* <i> HI
* <em> HI
* <mark> HI
* <small> HI
* <del> HI
* <ins> HI
* <sub> HI
* <sup> HI

---
## Quotation and Citation

 * blockquote:以稍微縮排的方式來表示引用

```html
<!DOCTYPE html>
<html>
<body>

<p>Browsers usually indent blockquote elements.</p>

<blockquote cite="http://www.worldwildlife.org/who/index.html">
For nearly 60 years, WWF has been protecting the future of nature. The world's leading conservation organization, WWF works in 100 countries and is supported by more than one million members in the United States and close to five million globally.
</blockquote>

</body>
</html>
```

 * bdo:反轉字體順序

```html
<!DOCTYPE html>
<html>
<body>

<p>If your browser supports bi-directional override (bdo), the next line will be written from right to left (rtl):</p>

<bdo dir="rtl">This line will be written from right to left</bdo>

</body>
</html>
```
---
## Comments(註解)
* Comment Tags:
```html
<!-- This is a comment -->

<p>This is a paragraph.</p>

<!-- Remember to add more information here -->
```
---
## Colors
* Border Color(邊邊的顏色):
```html
<!DOCTYPE html>
<html>
<body>

<h1 style="border: 2px solid Tomato;">Hello World</h1>

<h1 style="border: 2px solid DodgerBlue;">Hello World</h1>

<h1 style="border: 2px solid Violet;">Hello World</h1>

</body>
</html>
```

