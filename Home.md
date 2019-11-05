# 记笔记
## Github初识
###常用标签
* git commit
* git pull
* $ cd D:/workspace/firstone(文件所在根目录地址)//文件位置定位到firstone中
* 输入ls来查看firstone文件夹中有什么文件
* git add//git add simple-eg.txt 
* 输入 git commit -m “注释”//会知道操作了什么
* 输入git push origin master //提交成功

## HTML
### 元素：开始标签+内容+结束标签
1. 嵌套元素：<p><strong></strong></p>
2. "[块级元素](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements)"&"[内联元素](https://developer.mozilla.org/en-US/docs/Web/HTML/Inline_elements)"
3. 空元素eg:<img src="">
### 属性
* 一个属性必须包含如下内容：
1. 在元素和属性之间有个空格space (如果已经有一个或多个属性，就与前一个属性之间有一个空格.)
2. 属性后面紧跟着一个“=”符号.
3. 有一个属性值,由一对引号“ ”引起来.
eg:<p class="editor-note"></p>
* 布尔属性：他们只能有跟它的属性名一样的属性值  eg：disabled  <input type="text" disabled>
 
### 
![剖析HTML文档](https://s2.ax1x.com/2019/11/04/Kz3erF.png)
* <!DOCTYPE html>: 声明文档类型.
* <html></html>: <html>元素。这个元素包裹了整个完整的页面，是一个根元素。
* <head></head>: <head>元素. 这个元素是一个容器，它包含了所有你想包含在HTML页面中但不想在HTML页面中显示的内容。这些内容包括你想在搜索结果中出现的关键字和页面描述，CSS样式，字符集声明等等。以后的章节能学到更多关于<head>元素的内容。
* <meta charset="utf-8">: 这个元素设置文档使用utf-8字符集编码，utf-8字符集包含了人类大部分的文字。基本上他能识别你放上去的所有文本内容。毫无疑问要使用它，并且它能在以后避免很多其他问题。
* <title></title>: 设置页面标题，出现在浏览器标签上，当你标记/收藏页面时它可用来描述页面。
* <body></body>: <body>元素。 包含了你访问页面时所有显示在页面上的内容，文本，图片，音频，游戏等等。
### 实体引用： 在HTML中包含特殊字符![实体引用： 在HTML中包含特殊字符](https://s2.ax1x.com/2019/11/04/KzGSts.png)
### 注释<!--和-->

## head里面可以用的东西
* <title></title>
* <meta charset="utf-8">;<meta **name**="author" **content**="Chris Mills">
* <link rel="shortcut icon" sizes="144×144" href="favicon.ico" type="image/x-icon">//标签及浏览器每一个打开的页面中的标签页
* CSS 样式：eg:<link rel="stylesheet" href="my-css-file.css">//<link> 元素经常位于文档的头部。这个link元素有2个属性，rel="stylesheet"表明这是文档的样式表，而 href包含了样式表文件的路径：
* JavaScript让网页有交互功能：eg:<script src="my-js-file.js"></script>//<script> 部分没必要非要放在文档头部；实际上，把它放在文档的尾部（在 </body>标签之前）是一个更好的选择，这样可以确保在加载脚本之前浏览器已经解析了HTML内容（如果脚本加载某个不存在的元素，浏览器会报错）。

<script src="my-js-file.js"></script>
