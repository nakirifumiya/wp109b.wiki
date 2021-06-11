## [回主頁](https://github.com/nakirifumiya/wp109b/wiki/%E7%8E%8B%E6%BE%A4%E7%91%8B%E7%9A%84%E8%8B%A6%E7%97%9B%E4%B9%8B%E8%B7%AF)
---
## 第二周筆記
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