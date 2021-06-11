## [回主頁](https://github.com/nakirifumiya/wp109b/wiki/%E7%8E%8B%E6%BE%A4%E7%91%8B%E7%9A%84%E8%8B%A6%E7%97%9B%E4%B9%8B%E8%B7%AF)
---
## 第二周筆記pt.1
---
### 屬性(Attribute) 
* href Attribute:
  
  Hypertext Reference(超文本連結)
  
  Example:
```html
<!DOCTYPE html>
<html>
<body>

<h2>The href Attribute</h2>

<p>HTML links are defined with the a tag. The link address is specified in the href attribute:</p>

<a href="https://www.w3schools.com">Visit W3Schools</a>

</body>
</html>

```

* src Attribute:

  Example:
```html
<!DOCTYPE html>
<html>
<body>

<h2>The src Attribute</h2>
<p>HTML images are defined with the img tag, and the filename of the image source is specified in the src attribute:</p>

<img src="img_girl.jpg" width="500" height="600">

</body>
</html>

```
* alt Attribute:
如果圖像由於某種原因無法顯示。 這可能是由於網路連接速度過慢，或者 src 屬性中出錯，亦或者用戶使用的是屏幕閱讀器。

  Example:
```html
<!DOCTYPE html>
<html>
<body>

<h2>The alt Attribute</h2>
<p>The alt attribute should reflect the image content, so users who cannot see the image gets an understanding of what the image contains:</p>

<img src="img_girl.jpg" alt="Girl with a jacket" width="500" height="600">

</body>
</html>
```
* style Attribute:CSS有多種寫法，這是CSS嵌在HTML裡時的用法

  在HTML和CSS中使用3位元組共6個十六進位數字表示一種顏色，每位元組從00到FF，相當十進位數字從0到255，按順序前兩位是紅色的值，中間兩位是綠色的值，最後兩位是藍色的值。

  Example:
```html
<!DOCTYPE html>
<html>
<body>

<h2>The style Attribute</h2>
<p>The style attribute is used to add styles to an element, such as color:</p>

<p style="color:red;">This is a red paragraph.</p>

</body>
</html>
```
* lang Attribute(語言屬性):可用來指定語言

  Example:

```html
<!DOCTYPE html>
<html lang="en">
<body>
...
</body>
</html>
```
* title Attribute(標題屬性):

  Example:

```html
<!DOCTYPE html>
<html>
<body>

<h2 title="I'm a header">The title Attribute</h2>

<p title="I'm a tooltip">Mouse over this paragraph, to display the title attribute as a tooltip.</p>

</body>
</html>
```
---
---
## 排版跟字體
* 字體大小:範例展示了字體由大到小的寫法
  
  Example:

```html
<!DOCTYPE html>
<html>
<body>

<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>

</body>
</html>
```
* 水平線

  Example:

```html
<h1>This is heading 1</h1>
<p>This is some text.</p>
<hr>
<h2>This is heading 2</h2>
<p>This is some other text.</p>
<hr>
```
* 強制換行

  Example:

```html
<p>This is<br>a paragraph<br>with line breaks.</p>
```
* 不格式化

  Example:

```html
<pre>
  My Bonnie lies over the ocean.

  My Bonnie lies over the sea.

  My Bonnie lies over the ocean.

  Oh, bring back my Bonnie to me.
</pre>
```
---
---
<a href="#" class="back-to-top">︽to the top︽</a>