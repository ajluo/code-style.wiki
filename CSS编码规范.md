> ### css 校验
除了 css hack 和浏览器私有属性， 推荐使用 [w3c css validator](http://jigsaw.w3.org/css-validator/) 校验其余的代码

# CSS编码规范

## id 和类的命名
为 id 和样式类使用有意义或通用的名字，避免由于 css 命名更改引起的不必要的文档或模板改变
```css
/* 不推荐： 无意义 */
#yee-1901{}

/* 不推荐： 表现层的命名 */
.button-green{}
```
```css
/* 推荐: 具体 */
#gallery{}
#login{}
.video{}

/* 推荐: 通用 */
.effect{}
.alt{}
```

## 元素选择器
为了[性能原因](http://www.99css.com/archives/34)，请避免元素选择器和类选择器以及 id 选择器混用
```css
/* 不推荐 */
ul#example{}
div.error{}
```

```css
/* 推荐 */
#example{}
.error{}
```

## 简写属性名字
为了提高可读性，尽可能的使用简写属性
```css
/* 不推荐 */
border-top-style:none;
font-family:palatino, georgia, serif;
font-size:100%;
line-height:1.6;
padding-bottom:2em;
padding-left:1em;
padding-right:1em;
padding-top:0;
```

```css
/* 推荐 */
border-top:0;
font:100%/1.6 "palatino","georgia","serif";
padding:0 1em 2em;
```


## 0 和单位
对属性值为 0 的情况省略单位
```css
margin:0;
padding:0;
```


## 0 前缀情况
省略属性值中的 0 前缀
```css
font-size:.8em;
```

##16 进制的颜色值表示
尽可能使用 3 个字符的 16 进制颜色值
```css
/* 不推荐 */
color:#eebbcc;
```
```css
/* 推荐 */
color:#ebc;
```

##前缀
为了防止冲突，对于应用特定的样式附加应用前缀
```css
/* login page */
.login-help{} 
/* detail page */
#detail-note{} 
```

##Hack
避免 css hack ， 考虑使用特定浏览器前缀表示
```css
.IE-6 p{margin:1em 0;}
```
如果避免不了使用 css hack
一般情况下，不要使用 IE 条件注释：
```html
<!–[if IE]><![endif]–>
```
通用 Hack
```css
.all-IE{property:value\9;}
:root .IE-9{property:value\0/;}
.gte-IE-8{property:value\0;}
.lte-IE-7{*property:value;}
.IE-7{+property:value;}
.IE-6{_property:value;}
.not-IE{property//:value;}
@-moz-document url-prefix() { .firefox{property:value;} }
@media all and (-webkit-min-device-pixel-ratio:0) { .webkit{property:value;} }
@media all and (-webkit-min-device-pixel-ratio:10000),not all and (-webkit-min-device-pixel-ratio:0) { .opera{property:value;} }
@media screen and (max-device-width: 480px) { .iphone-or-mobile-s-webkit{property:value;} }
```
强烈建议使用更优雅的hack方式
```css
/* for ie-6 */
.selector .child{property:value;} 
/* except ie-6 */
.selector > .child{property:value;} 
```

##属性声明顺序
推荐按属性相关性排序：块类型/尺寸、内/外边距、文字对齐、字体、颜色、边框、背景及其他属性
```css
position:relative;
float:left;
*display:inline;
margin:10px;
pading:10px;
width:600px;
height:80px;
line-height:20px;
text-indent:10px;
text-align:center;
font-size:12px
font-weight:700;
font-family:"Tahoma";
color:#000;
border:1px solid #eee;
-moz-border-radius:4px;
-webkit-border-radius:4px;
border-radius:4px;
background:#fff;
```

##缩进
块的内容应该被缩进，推荐使用四个空格来表示缩进
```css
@media screen, projection{
    html{
        background:#fff;
        color:#444;
    }
}
```

##分号
使用分号结束单个属性的定义
```css
/* 不推荐 */
.test {
  display: block;
  height: 100px
}
```
```
/* 推荐 */
.test {
  display: block;
  height: 100px;
}
```

##空格
去除多余空格
```css
/* 不推荐 */
.test {
  display: block;
}
```
```css
/* 推荐 */
.test{
  display:block;
}
```

##空行
多个选择器间以行分隔，多个声明间推荐在一行内，整个样式表内风格必须统一
```css
/* 不推荐 */
a:focus, a:active {
  position: relative; top: 1px;
}
```
```css
/* 推荐 */
h1,
h2,
h3{font-weight: normal;line-height: 1.2;}
```
多个css规则间不分隔
```css
html,
body{margin:0;padding:0;}
body{margin:0 auto;width:990px;background:#fff;}
```

##引号
尽可能使用双引号，迫不得已时使用单引号
```css
/* 不推荐 */
@import url(//www.google.com/css/maia.css);
html {
  font-family: open sans, arial, sans-serif;
}
```
```css
/* 推荐 */
@import url("http://www.google.com/css/maia.css");
html{
  font-family:"open sans","arial","sans-serif";
}
```


##注释
成组的css规则间用块状注释分离;
```css
/* Header */
#login-header {}
#login-header-below {}
/* Footer */
#login-footer {}
#login-footer-below {}
/* Gallery */
.login-gallery {}
.login-gallery-other {}
```

## 参考文档
http://www.w3.org/TR/CSS/  
http://reference.sitepoint.com/css/  
http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml    
http://docs.kissyui.com/docs/html/tutorials/styleguide/css-coding-style.html  
http://nanqiu.github.com/styleguide/  
http://doc.42qu.com/index.html  