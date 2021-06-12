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
* Color Values(色值):在 HTML 中，還可以使用 RGB 值、HEX 值、HSL 值、RGBA 值和 HSLA 值指定顏色。
以下三個 <div> 元素的背景顏色設置為 RGB、HEX 和 HSL 值

![](https://github.com/nakirifumiya/wp109b/blob/d6e575d2b48f555dc212f81e745cf8b6c3584d1b/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-11%20105920.png)

Example:
```html
<!DOCTYPE html>
<html>
<body>

<p>Same as color name "Tomato":</p>

<h1 style="background-color:rgb(255, 99, 71);">rgb(255, 99, 71)</h1>
<h1 style="background-color:#ff6347;">#ff6347</h1>
<h1 style="background-color:hsl(9, 100%, 64%);">hsl(9, 100%, 64%)</h1>

<p>Same as color name "Tomato", but 50% transparent:</p>
<h1 style="background-color:rgba(255, 99, 71, 0.5);">rgba(255, 99, 71, 0.5)</h1>
<h1 style="background-color:hsla(9, 100%, 64%, 0.5);">hsla(9, 100%, 64%, 0.5)</h1>

<p>In addition to the predefined color names, colors can be specified using RGB, HEX, HSL, or even transparent colors using RGBA or HSLA color values.</p>

</body>
</html>
```

![](https://github.com/nakirifumiya/wp109b/blob/d8d4d671b5a6b499eb65219debb924ff1c7659b3/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20182337.png)

---

# CSS

* 行內樣式 - 通過在 HTML 元素中使用 style 屬性

```html
<!DOCTYPE html>
<html>
<body>

<h1 style="color:blue;">A Blue Heading</h1>

<p style="color:red;">A red paragraph.</p>

</body>
</html>
```

* 內部樣式 - 通過在 <head> 部分使用 <style> 元素

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {background-color: powderblue;}
h1   {color: blue;}
p    {color: red;}
</style>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

* 外部樣式 - 通過使用 <link> 元素鏈接到外部 CSS 文件

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

* 透過CSS使版面呈現統一的風格
* 字體以及字體大小
```html
<!DOCTYPE html>
<html>
<head>
<style>
h1 {
  color: blue;
  font-family: verdana;
  font-size: 300%;

}
p  {
  color: red;
  font-family: courier;
  font-size: 160%;
}
</style>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```
* 使每個P都有外框
```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  border: 2px solid powderblue;
}
</style>
</head>
<body>

<h1>This is a heading</h1>

<p>This is a paragraph.</p>
<p>This is a paragraph.</p>
<p>This is a paragraph.</p>

</body>
</html>
```


  
* CSS Box Model(盒子模型):Box Model 主要由四個部分主成，由內而外分別是 Content (內容)、Padding (內邊距)、Border (邊框) 和 Margin (外邊距)

![](https://github.com/nakirifumiya/wp109b/blob/7c0e3d698dbff50850c3aebf0ba5e2f0f5226a16/ss/css-box-model-01.jpg)

* Padding (內邊距):
```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  border: 2px solid powderblue;
  padding: 30px;
}
</style>
</head>
<body>

<h1>This is a heading</h1>

<p>This is a paragraph.</p>
<p>This is a paragraph.</p>
<p>This is a paragraph.</p>

</body>
</html>
```
* Margin (外邊距):
```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  border: 2px solid powderblue;
  margin: 50px;
}
</style>
</head>
<body>

<h1>This is a heading</h1>

<p>This is a paragraph.</p>
<p>This is a paragraph.</p>
<p>This is a paragraph.</p>

</body>
</html>
```
---
## Links
### The target Attribute(目標屬性):
  

* _self - 默認。 在單擊時在同一窗口/選項卡中打開文檔

* _blank - 在新窗口或選項卡中打開文檔

* _parent - 在父框架中打開文檔

* _top - 在整個窗口中打開文檔



  
### Absolute URLs vs. Relative URLs:

兩個示例上都在 href 屬性中使用了絕對 URL（完整的網址）。

本地鏈接（指向同一網站內頁面的鏈接）使用相對 URL（不帶“```https://www```”部分）指定：
```html
<h2>Absolute URLs</h2>
<p><a href="https://www.w3.org/">W3C</a></p>
<p><a href="https://www.google.com/">Google</a></p>

<h2>Relative URLs</h2>
<p><a href="html_images.asp">HTML Images</a></p>
<p><a href="/css/default.asp">CSS Tutorial</a></p>
```