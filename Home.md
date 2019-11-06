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
## 列表 Lists
1. 无序 Unordered
<ul>
  <li>豆浆</li>
  <li>油条</li>
  <li>豆汁</li>
  <li>焦圈</li>
</ul>
2. 有序 Ordered
<ol>
  <li>沿着条路走到头</li>
  <li>右转</li>
  <li>直行穿过第一个十字路口</li>
  <li>在第三个十字路口处左转</li>
  <li>继续走 300 米，学校就在你的右手边</li>
</ol>
3. 嵌套列表 Nesting lists
<ol>
  <li>先用蛋白一个、盐半茶匙及淀粉两大匙搅拌均匀，调成“腌料”，鸡胸肉切成约一厘米见方的碎丁并用“腌料”搅拌均匀，腌渍半小时。</li>
  <li>用酱油一大匙、淀粉水一大匙、糖半茶匙、盐四分之一茶匙、白醋一茶匙、蒜末半茶匙调拌均匀，调成“综合调味料”。</li>
  <li>鸡丁腌好以后，色拉油下锅烧热，先将鸡丁倒入锅内，用大火快炸半分钟，炸到变色之后，捞出来沥干油汁备用。</li>
  <li>在锅里留下约两大匙油，烧热后将切好的干辣椒下锅，用小火炒香后，再放入花椒粒和葱段一起爆香。随后鸡丁重新下锅，用大火快炒片刻后，再倒入“综合调味料”继续快炒。
    <ul>
      <li>如果你采用正宗川菜做法，最后只需加入花生米，炒拌几下就可以起锅了。</li>
      <li>如果你在北方，可加入黄瓜丁、胡萝卜丁和花生米，翻炒后起锅。</li>
    </ul>
  </li>
</ol>


## 重点强调
### 强调
* <p>I am <em>glad</em> you weren't <em>late</em>.</p>
### 非常重要
* <p>This liquid is <strong>highly toxic</strong> —
if you drink it, <strong>you may <em>die</em></strong>.</p>
### 斜体字、粗体字、下划线...
* <i> 被用来传达传统上用斜体表达的意义：外国文字，分类名称，技术术语，一种思想……
* <b> 被用来传达传统上用粗体表达的意义：关键字，产品名称，引导句……
* <u> 被用来传达传统上用下划线表达的意义：专有名词，拼写错误……
## 超链接
<p>I'm creating a link to
<a href="https://www.mozilla.org/en-US/"
   title="The best place to find more information about Mozilla's
          mission and how to contribute">the Mozilla homepage</a>.
</p>
* 块级链接
<a href="https://www.mozilla.org/en-US/">
  <img src="mozilla-image.png" alt="mozilla logo that links to the mozilla homepage">
</a>
## 统一资源定位符(URL)与路径(path)快速入门
1. 统一资源定位符（英文：Uniform Resource Locator，简写：URL）是一个定义了在网络上的位置的一个文本字符串。
* 指向当前目录：href="contacts.html"、
* 指向子目录： href="projects/index.html"
* 指向上级目录：href="../pdfs/project-brief.pdf"
2. 文档片段：href="contacts.html#Mailing_address"
## 绝对URL和相对URL
* 绝对URL：指向由其在Web上的绝对位置定义的位置
* 相对URL： 指向与您链接的文件相关的位置
## 电子邮件链接：<a href="**mailto:**nowhere@mozilla.org">Send email to nowhere</a>

## 描述列表 (description list)
<dl>
  <dt>内心独白</dt>
    <dd>戏剧中，某个角色对自己的内心活动或感受进行念白表演，这些台词只面向观众，而其他角色不会听到。</dd>
  <dt>语言独白</dt>
    <dd>戏剧中，某个角色把自己的想法直接进行念白表演，观众和其他角色都可以听到。</dd>
  <dt>旁白</dt>
    <dd>戏剧中，为渲染幽默或戏剧性效果而进行的场景之外的补充注释念白，只面向观众，内容一般都是角色的感受、想法、以及一些背景信息等。</dd>
</dl>

## 引用
* 块引用
<blockquote cite="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/blockquote">
  <p>The <strong>HTML <code>&lt;blockquote&gt;</code> Element</strong> (or <em>HTML Block
  Quotation Element</em>) indicates that the enclosed text is an extended quotation.</p>
</blockquote>
* 行内引用

## 缩略语
<p>我们使用 <**abbr title=**"超文本标记语言（Hypertext Markup Language）">HTML**</abbr>** 来组织网页文档。</p>

## 上标和下标
<p>咖啡因的化学方程式是 C<sub>8</sub>H<sub>10</sub>N<sub>4</sub>O<sub>2</sub>。</p>
<p>如果 x<sup>2</sup> 的值为 9，那么 x 的值必为 3 或 -3。</p>

## HTML 验证
https://validator.w3.org/