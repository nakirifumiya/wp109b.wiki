## [回主頁](https://github.com/nakirifumiya/wp109b/wiki/%E7%8E%8B%E6%BE%A4%E7%91%8B%E7%9A%84%E8%8B%A6%E7%97%9B%E4%B9%8B%E8%B7%AF)
---
## 第三周筆記
---
## CSS Introduction(CSS介紹):

  CSS 用於定義網頁的樣式，包括不同設備和屏幕尺寸的設計、佈局和顯示變化。
```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-color: lightblue;
}

h1 {
  color: white;
  text-align: center;
}

p {
  font-family: verdana;
  font-size: 20px;
}
</style>
</head>
<body>

<h1>My First CSS Example</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

---

## CSS Syntax(CSS語法):

![](https://github.com/nakirifumiya/wp109b/blob/59ea8037f23da3be37d18b24c11767b1afaa9ce9/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20223958.png)

---

## CSS Selectors(CSS選擇器):

* The CSS element Selector:
![](https://github.com/nakirifumiya/wp109b/blob/1df2246f46ea7f57b5736947dbb9c7ffac4b6422/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20224618.png)

* The CSS id Selector:
![](https://github.com/nakirifumiya/wp109b/blob/1df2246f46ea7f57b5736947dbb9c7ffac4b6422/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20224631.png)

* The CSS class Selector:
![](https://github.com/nakirifumiya/wp109b/blob/1df2246f46ea7f57b5736947dbb9c7ffac4b6422/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20224642.png)

---

## How To Add CSS(如何加入CSS):

* External CSS(由外部加入CSS):
```html
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="mystyle.css">
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```
 
* Internal CSS(由內部加入CSS):
```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-color: linen;
}

h1 {
  color: maroon;
  margin-left: 40px;
} 
</style>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```
* Inline CSS(行內加入CSS):
```html
<!DOCTYPE html>
<html>
<body>

<h1 style="color:blue;text-align:center;">This is a heading</h1>
<p style="color:red;">This is a paragraph.</p>

</body>
</html>
```

---

## CSS Comments(CSS註解):
```html
/* This is a single-line comment */
p {
  color: red;
}
```

---

## CSS Colors(CSS顏色):
* CSS Background Color:
![](https://github.com/nakirifumiya/wp109b/blob/43105c59f9db52cfb309cd974a4e9c49b7b99fcb/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20225547.png)

* CSS Text Color:
![](https://github.com/nakirifumiya/wp109b/blob/48ad7833aedf363f56327a82355b800bde9ef452/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20225821.png)

---

## CSS Box Model(CSS盒子模型):
![](https://github.com/nakirifumiya/wp109b/blob/4ef63a74f5a5f4728d3cb2ad55f778987e4e8032/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20230018.png)

---

## CSS Borders(CSS邊框):
![](https://github.com/nakirifumiya/wp109b/blob/a41650d70d3074a85dde06ab921b5e3ce1a0a421/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20230415.png)
```html
p.dotted {border-style: dotted;}
p.dashed {border-style: dashed;}
p.solid {border-style: solid;}
p.double {border-style: double;}
p.groove {border-style: groove;}
p.ridge {border-style: ridge;}
p.inset {border-style: inset;}
p.outset {border-style: outset;}
p.none {border-style: none;}
p.hidden {border-style: hidden;}
p.mix {border-style: dotted dashed solid double;}
```
* result:
![](https://github.com/nakirifumiya/wp109b/blob/b80f6620d27ec4933c4a88a8b00d8d138004f179/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20230520.png)

---

## CSS Margins:
```html
<!DOCTYPE html>
<html>
<head>
<style>
div {
  border: 1px solid black;
  margin-top: 100px;
  margin-bottom: 100px;
  margin-right: 150px;
  margin-left: 80px;
  background-color: lightblue;
}
</style>
</head>
<body>

<h2>Using individual margin properties</h2>

<div>This div element has a top margin of 100px, a right margin of 150px, a bottom margin of 100px, and a left margin of 80px.</div>

</body>
</html>
```
---

## CSS Padding:
```html
<!DOCTYPE html>
<html>
<head>
<style>
div {
  border: 1px solid black;
  background-color: lightblue;
  padding-top: 50px;
  padding-right: 30px;
  padding-bottom: 50px;
  padding-left: 80px;
}
</style>
</head>
<body>

<h2>Using individual padding properties</h2>

<div>This div element has a top padding of 50px, a right padding of 30px, a bottom padding of 50px, and a left padding of 80px.</div>

</body>
</html>
```
---

## CSS Height and Width:
![](https://github.com/nakirifumiya/wp109b/blob/e34c7d91fb5faa2570d2ba2562098c33f7680406/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20230815.png)

---

## CSS Outline:
略

---

## CSS Text:
* Text Color and Background Color:
![](https://github.com/nakirifumiya/wp109b/blob/14016d5cdc6930387526c593d9e8c67a89baa20b/ss/1211.png)
* Text Alignment:
![](https://github.com/nakirifumiya/wp109b/blob/14016d5cdc6930387526c593d9e8c67a89baa20b/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20231231.png)
* Text Direction:
![](https://github.com/nakirifumiya/wp109b/blob/14016d5cdc6930387526c593d9e8c67a89baa20b/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20231251.png)
* Vertical Alignment:
```html
<!DOCTYPE html>
<html>
<head>
<style>
img.a {
  vertical-align: baseline;
}

img.b {
  vertical-align: text-top;
}

img.c {
  vertical-align: text-bottom;
}

img.d {
  vertical-align: sub;
}

img.e {
  vertical-align: super;
}
</style>
</head>
<body>

<h1>The vertical-align Property</h1>

<h2>vertical-align: baseline (default):</h2>
<p>An <img class="a" src="sqpurple.gif" width="9" height="9"> image with a default alignment.</p> 

<h2>vertical-align: text-top:</h2>
<p>An <img class="b" src="sqpurple.gif" width="9" height="9"> image with a text-top alignment.</p> 

<h2>vertical-align: text-bottom:</h2>
<p>An <img class="c" src="sqpurple.gif" width="9" height="9"> image with a text-bottom alignment.</p>

<h2>vertical-align: sub:</h2>
<p>An <img class="d" src="sqpurple.gif" width="9" height="9"> image with a sub alignment.</p> 

<h2>vertical-align: sup:</h2>
<p>An <img class="e" src="sqpurple.gif" width="9" height="9"> image with a super alignment.</p>

</body>
</html>
```
* result:

![](https://github.com/nakirifumiya/wp109b/blob/14016d5cdc6930387526c593d9e8c67a89baa20b/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20231312.png)

---

## CSS Fonts:
略

---

## CSS Icons:
![](https://github.com/nakirifumiya/wp109b/blob/edf74dd173785608bfdccddc6320770c1107eec8/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20231953.png)

---

## CSS Links:
![](https://github.com/nakirifumiya/wp109b/blob/ade354322db362be1fa596ee6b4b3396850b7710/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20232116.png)

---

## CSS Lists:
```html
<!DOCTYPE html>
<html>
<head>
<style>
ul.a {
  list-style-type: circle;
}

ul.b {
  list-style-type: square;
}

ol.c {
  list-style-type: upper-roman;
}

ol.d {
  list-style-type: lower-alpha;
}
</style>
</head>
<body>

<h2>Lists</h2>
<p>Example of unordered lists:</p>
<ul class="a">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ul>

<ul class="b">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ul>

<p>Example of ordered lists:</p>
<ol class="c">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ol>

<ol class="d">
  <li>Coffee</li>
  <li>Tea</li>
  <li>Coca Cola</li>
</ol>

</body>
</html>
```
![](https://github.com/nakirifumiya/wp109b/blob/ade354322db362be1fa596ee6b4b3396850b7710/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20232155.png)

---

## CSS Tables:
![](https://github.com/nakirifumiya/wp109b/blob/a6ae60599d91fd3e5eb228cf9c92c7a794b9349c/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20232446.png)

---

## CSS Layout - The display Property:
* display: none;  通常與 JavaScript 一起使用來隱藏和顯示元素，而無需刪除和重新創建它們
* display: inline; 一個接一個不換行
* display: block;  會換行

---

## CSS Layout - width and max-width:
```html
<!DOCTYPE html>
<html>
<head>
<style>
div.ex1 {
  width: 500px;
  margin: auto;
  border: 3px solid #73AD21;
}

div.ex2 {
  max-width: 500px;
  margin: auto;
  border: 3px solid #73AD21;
}
</style>
</head>
<body>

<h2>CSS Max-width</h2>

<div class="ex1">This div element has width: 500px;</div>
<br>

<div class="ex2">This div element has max-width: 500px;</div>

<p><strong>Tip:</strong> Drag the browser window to smaller than 500px wide, to see the difference between 
the two divs!</p>

</body>
</html>
```

---

## CSS Layout - The position Property:

* position: absolute:
![](https://github.com/nakirifumiya/wp109b/blob/4ec329311f08a094c6b6344a7f64c4cebf1b82cd/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20234519.png)
* position: sticky:
![](https://github.com/nakirifumiya/wp109b/blob/4ec329311f08a094c6b6344a7f64c4cebf1b82cd/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20234535.png)
* position: fixed:
![](https://github.com/nakirifumiya/wp109b/blob/4ec329311f08a094c6b6344a7f64c4cebf1b82cd/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20234606.png)
* position: relative:
![](https://github.com/nakirifumiya/wp109b/blob/4ec329311f08a094c6b6344a7f64c4cebf1b82cd/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20234619.png)
* position: static:
![](https://github.com/nakirifumiya/wp109b/blob/4ec329311f08a094c6b6344a7f64c4cebf1b82cd/ss/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202021-06-12%20234633.png)

---
---
<a href="#" class="back-to-top">︽to the top︽</a>