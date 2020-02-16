# 设置：文件->首选项->设置（是否换行，文字大小）
# 快捷键：
ctrl+Y前进
shift+end:从头开始选中一行
shift+home:从尾开始选中一行
shift+alt+↓：快速复制一行
alt+↑/↓：快速移动一行
tab+shift:向前缩进
多光标：alt+鼠标“左”键
选择相同元素的下一个：ctrl+d(得先选中一个)
创建标签的快捷键：单词+tab键
# 快速建立初始代码：！+tab
<!DOCTYPE html>//文档声明：告诉浏览器这是一个html文件
<html lang="en">//html的最外层标签，包裹着所有的html标签代码，lang="en"表示是一个英文网站，lang="zh-CN"中文
<head>
    <meta charset="UTF-8">//元信息：是编写网页中的辅助信息  charset="UTF-8"  国际编码，让网页不出现乱码
    <title>Document</title>
</head>
<body>
    
</body>
</html>

# 快速创建
## div#parent>div#box
###   
<div id="parent">
        <div id="box"></div>
</div>
## div{$}*3
###     
    <div>1</div>
    <div>2</div>
    <div>3</div>

# 注释：<!--    -->
意义：①把暂时不用的代码注释起来，方便以后使用②对开发人员进行提示
快速添加注释与删除注释：①ctrl+/②shift+alt+a(需要选中要加注释的部分)



# 在一个网页中，H1标题最终要，而且一个.html文件只能有一个H1

# 文本修饰标签
<strong>加粗</strong>
<em>斜体</em>
<sub>下标</sub>
<sup>上标</sup>
<del>删除文本</del><ins>插入文本</ins>（注：一般配合使用）


# 图片标签
## img->单标签
### src:引入图片的地址  src="图片地址"
### alt：当图片出现问题的时候，会出现一段友好的提示文字  alt="对图片的注解"
### title:鼠标放到图片上的提示信息
### width,height:图片的大小


# 链接标签
## a->双标签
### href属性：链接的地址
target属性：可以改变链接打开的方式，默认情况下：在当前页面打开_self  新窗口打开：_blank
## base->单标签：作用就是改变链接的默认行为的，所有链接都在新窗口打开（一般写在head当中）


## 跳转锚点
### href="#XXX"  id="XXX"
### href="#XXX"  name="XXX"(name属性加给a标签)


# 特殊字符
## &+字符
## 作用：解决冲突等（比如：左右尖括号，空格等）
## &lt;&gt;&nbsp;


# 列表标签
## 无序列表 ->ul li 符合嵌套的规范
ul和li之间不能有其他的标签，但是li里面可以有
type属性：改变前面标记的样式（一般都是用css去控制）
## 有序列表 ->ol li 一般用的比较少，可以用无序列表实现
## 定义列表 ->dl dt dd 列表项需要添加标题和对标题进行描述的内容
注：列表之间可以互相嵌套形成多级列表


# 表格标签 ->table tr th td caption等
注：它们之间是有嵌套关系的，要符合嵌套规范
语义化标签：tHead,tBody,tFoot(只有tBody可以多次出现 )
相关属性：border;cellpadding;colspan；rowspan;
align:left,center,right
valign:top,middle,bottom


# 表单标签 ->form,input/textarea
## input标签有一个type属性，决定是什么控件
属性值有：text;checkbox;password;radio;file;submit;reset
## textarea cols:列 rows:行
## select:selected（初始被选择）;disabled（不可选）;size（显示几个选项）;multiple（多选，比如上传文件时候）
## lable:id;for（辅助表单，让可选择的范围变大）;name


# div和span
div:做一个区域划分的块
span:对文字进行修饰的内联

# css基本语法
选择器 {属性1：值1；属性2：值2； }
# css样式的引入方法
## 1.内联样式：style属性
## 2.内部样式：style标签
### 区别：内部样式的代码可以复用，符合W3C的规范标准，将结构与样式分开处理
## 3.外部样式：引入一个单独的css文件
通过link标签引入外部资源，rel属性指定资源跟页面的关系，href属性指定资源的地址<link rel="stylesheet" href="./common.css">
通过@import方式引入外部样式（这种方式有很多问题，不建议使用）


# css中的颜色表示法：单词表示法；十六进制表示法；rgb表示法

# css背景样式
## background-color/image/repeat/position/attachment
### background-image:url(地址)
### background-repeat：repeat-x;repeat-y;repeat(x,y);no-repeat
### background-position:x y(数字/单词x:left,center,right;y:top,center,bottom)
### background-attachment:背景图随滚动条移动的方式scroll(默认值)背景位置是按照当前元素进行偏移;fixed背景位置按照浏览器进行偏移

# css边框的样式:border-style/width/color
## border-style:solid/dashed(虚线)/dotted（点线）
## 单独对某一条边进行单独设置：border-left/right/top/bottom-style/width/color
## 透明颜色：transparent

# css文字样式
## font-family:字体类型（Arial/'Times New Roman'/微软雅黑/宋体）
### 衬线体与非衬线体
### 多个字体逗号隔开；字体名字出现空格要用引号‘’
## font-size:字体大小；默认16px
## font-weight:字体粗细（normal/bold/数值：100-900 100-500正常500-900加粗）
## font-style:normal/italic(oblique也表示斜体，用的比较少)

# css段落样式
## text-decoration:下划线underline/删除线line-through/上划线overline/none（添加多个文本修饰用空格隔开）
## text-transform:文本大小写lowercase/uppercase/capitalize(首字母大写)
## text-indent:文本缩进2em
### em单位，相对单位，一个em永远都是跟字体大小相同
## text-align:文本对齐方式left/right/center/justify
## line-height:行高（上边距+下边距+字体大小）上下边距等价
### number（px）/scale(比例值：跟文字大小成比例)
## letter-spacing:定义字间距
## word-spacing:定义词间距（针对英文）
### 英文和数字的不自动折行问题-强制折行：word-break:break-all(非常强烈的折行);world-wrap:break-word（不是那么强烈的折行，会产生一些空白区域）

# css复合样式:通过空格隔开,有的无所谓顺序,font必须遵循顺序
## background:red url() no-repeat 0 0;
## border:1px red solid;
## font:size,family(最少要有两个值)
### size,family(最少要有两个值)
### weight style size family
### style weight size family
### weight style size/line-height family


# css选择器
## ID选择器： css:#elem{}   html:id="elem"（快速创建的方法：div#选择器名+Tab）
### 在一个页面，ID是唯一的
### 命名的规范：有字母/数字/下划线/_/-组成，第一位不能是数字
### 命名方式：驼峰式（searchButton小驼峰/SearchButton大驼峰）下划线式 短线式
## 

## class选择器：  css:.elem{}   html:class="elem"（快速创建:div.选择器名+Tab）
### class选择器可以复用
### 可添加多个class样式  用空格隔开
### 多个样式的时候，样式的优先级根据css中的顺序决定，而不是class属性的顺序
### 标签+类的写法

## 标签选择器/TAG选择器：div{}  <div>...</div>
### ①去掉某些标签的默认样式时②复杂的选择器中  如：层次选择器

## 群组选择器：用逗号隔开  div,#first,.second{background: hotpink;}

## 通配选择器：*{} （所有标签都适用，一锅端）

## 层次选择器
### 后代：M N{}/M下的所有N
### 父子：M>N{}/紧挨着M的N
### 兄弟：M~N{}/当前M下的所有兄弟N标签
### 相邻：M+N{}/相邻的下一个，中间隔着不可，前面不可

## 属性选择器div[class]{}/div[class=box]{完全匹配}/div[class*=box]{部分匹配} /div[class^=box]{起始}/div[class$=box]{结束匹配}/div[class][id]

## 伪类选择器：CSS伪类用于向某些元素添加特殊的效果，一般用于初始样式添加不上的时候，用伪类来添加  M：伪类{}  
### :link 访问前的样式（只能添加给a标签）   :visited 访问后的样式（只能添加给a标签）    :hover 鼠标移入时的样式（所有标签） :active  鼠标按下时的样式（所有标签） 
### 顺序：LVHA
### 一般网站之设置a{} a:hover{}

### :after  :before 通过伪类的方式给元素添加一个文本内容  例子：div:after{content:""} :cheaked（被选择）  :disabled   :focus（获取光标）  都是针对表单元素的 

### 结构性伪类选择器 nth-of-type() 角标从1开始  1表示第一项 /n 值表示从0到无穷大 n 2n 2n+1  nth-child()[区别](https://www.cnblogs.com/pssp/p/5991029.html)
### first-of-type
### last-of-type
### only-of-type

# css的样式继承：文字相关的样式可以被继承，布局相关的样式不能被继承（默认是不能被继承的，但是可以设置继承属性 inherit值）
# css优先级
## 相同样式优先级，后面的优先级高
## 内部样式与外部样式，按先后顺序
## 单一样式优先级：style行间>id>class>tag（标签）>*（通配）>继承
## ! important:提升样式优先级，非规范方式，不建议使用（不能对继承的属性进行优先级提升）
## 标签+类>单类
## 群组优先级：群组选择器与单一选择器的优先级相同，靠后写的优先级高
## 层次优先级
### 权重比较
### 约分比较 

# css盒子模型
## 组成：content(物品)->padding（盒子内填充物）->border（盒子）->margin（盒子与其他盒子的距离）
### content：内容区域，由宽高决定
### padding：内边距 padding-left/right/top/bottom 
### margin:外边距
### 注：①背景颜色会填充到margin以内的区域（包括：content区域，padding区域，border区域，不包括margin）②文字会在content区域③padding不能出现负数值，margin可以

# 盒子模型的一些问题
## margin叠加问题，出现在上下margin同时存在的时候，会取值上下两个值中较大的那个
## margin传递的问题，只会出现在嵌套的结构中，且只有margin-top有传递问题，其他三个方向没有
## 解决办法①给父容器加边框②用父元素的padding控制

# 盒子模型扩展
## margin左右自适应可以（上下不可以），margin-left：auto；居右   margin-right：auto；居右    margin：0 anto；居中
## width，height不设置的时候，会自动计算大小，节省代码

# 标签分类
## 按类型A~block：div,p,ul,li,h1...特性：①独占一行②支持所有样式③不写宽的话跟父元素的宽相同④所占区域是一个矩形B~inline:span,a,em,strong,img...①挨在一起，不独占一行②有些样式不支持③不写宽度的话大小由内容决定④所占区域不一定为矩形⑤内联标签之间有空隙，由换行引起C~inline-block:input,select...①挨在一起，但是支持宽高。。。
## 布局一般用块标签，修饰文本一般用内联标签

# 显示框的类型
## display：block/inline/inline-block/none
## display：none不占空间的隐藏 visibility:hidden占空间的隐藏

# 标签嵌套规范
## ul li；dl dt dd；table tr td；
## 块能够嵌套内联
    <div>
        <span></span>
        <a href=""></a>
    </div>
块能够嵌套块
    <div>
        <div></div>
    </div>
特殊：
    <p>
        <div></div>
    </p>
内联不能嵌套块
错误写法：
    <span>
        <div></div>
    </span>
特殊：
    <a href="">
        <div></div>
    </a>

# 溢出隐藏
## overflow：visible（默认）/hidden/scroll/auto/x轴，y轴

# 透明度与手势
## opacity：0透明~1不透明  0.5半透明
## 占空间，所有的子内容也受影响
## rgba（）只针对背景rgba（255，0，0，0.5）
## cursor：手势(改变鼠标样式)  默认：default
## 要自定义手势的话：准备图片格式为：.ico;.cur
## cursor:url(./img/cursor.ico),auto;

# 最大最小宽高
## min-width；min-height；max-width；max-height；

# css reset
## *{margin：0；padding：0；}
## ul(list-style:none;)
## a{text-decoration:none;color:#666;}
## a:hover{text-decoration：under-line；color：red；}

例子：https://blog.csdn.net/brain_bo/article/details/81560444

# 写具体页面页面的时候或一个布局效果的时候
## 1.写结构
## 2.css重置样式
### 3.写具体样式
## img{display:block;}


# flex

## 加给父容器的属性

## display：flex；搭配margin:auto;即可上下左右居中；当子元素得宽度大于父元素时就会调整每个子元素的宽度自己适配
## flex-direction:row(默认值，行，从左至右)row-reverse(行，反向)/column(垂直方向)/column-reverse(垂直反向)/
## flex-wrap：用来控制子项整体单行显示还是折行显示nowrap(默认值，表示单行显示不换行)/wrap(宽度不足，换行显示)/wrap-reverse(宽度不足，换行显示，但是从下面开始)
## flex-flow:flex-direction和flex-wrap的缩写，第一个值表示方向，第二个值表示换行，中间用空格隔开（前两个的复合写法）
## justify-content:决定了主轴方向上子项的对齐和分布方式flex-start(默认)/flex-end()/center(居中)/space-between(两端居中对齐)/space-around(环绕)/space-evenly(均匀)
## align-items(一行当中每个子项的排列)：中的items指的就是flex子项们，所以就是flex子项们相对于flex容器在侧轴方向上的对齐方式stretch(默认值，flex子项拉伸)/flex-start(容器顶部对齐)/flex-end(容器底部对齐)/center(垂直居中对齐)
## align-content(多行之间的对齐方式)跟justify-content是相似且对立的属性，如果子项只有一行，则没效果stretch()/flex-start()/flex-end()/center()/space-between()/space-around()/space-evenly

## 加给子容器的属性

## order改变一个flex子项的排序位置，默认为0，小于0位置靠前，大于0位置靠后；#box div:nth-child(){order:}
## flex-grow对空白空间的的处理；默认值及最小值为0，1表示剩余空间全部占满；剩余空间总和为1
## flex-shrink空间不够，收缩；默认值为1(收缩)，最小值为0(不收缩)；
## flex-basis分配剩余空间之前的默认大小，固定值，单位为px
## flex是flex-grow，flex-shrink，flex-basis的复合写法；3个值，默认flex：0 1 auto；
## align-self相当于父容器的align-content只是变成针对某一个的


# Grid网格布局：是一个二维的布局方法，横纵两个方向总是同时存在
## 作用在grid容器上
## grid-template-rows和grid-template-columns是对网格进行横纵划分，形成二维布局，单位可以是像素/百分比/自适应/fr(网格剩余空间比例单位)如果需要多个横纵网格可以用repeat(个数，值)；
### grid-template-columns:100px 100px 200px;三列/grid-template-columns:1fr 1fr 1fr;三列，而且列宽相同/简化成：rid-template-columns:repeat（3，1fr）;
### grid-template-rows:100px auto 25%;三行/grid-template-columns:1fr 1fr 1fr;三行，而且行宽相同；/简化成：grid-template-columns:repeat（3，1fr）;

## grid-template-areas和grid-template；grid-template-areas是给网格划分区域的，grid子项只要使用grid-area属性指定其隶属于哪个区；grid-template是grid-template-rows，grid-template-columns和grid-template-areas的缩写
### 父元素上grid-template-areas：
“a1 a1 a1”
“a2 a2 a3”
“a2 a2 a3”；
3个子元素上：
：nth-child(1){a1};
：nth-child(2){a2};
：nth-child(3){a3};
### grid-template：
“a1 a1 a1”1fr
“a2 a2 a3”1fr
“a2 a2 a3”1fr
/1fr1fr1fr；
## grid-column-gap和grid-row-gap用来定义网格中网格间隙的尺寸
### grid-column-gap：10px；
### grid-row-gap：10px；
### grid-gap是grid-column-gap和grid-row-gap的复合写法，两个值，第一个值是横向的，第二个值是纵向的；
## justify-items和align-items；align-items指定“网格内的元素在当前网格内的”水平呈现方式，是水平拉伸显示还是左中右对齐；align-items指定了网格元素的垂直呈现方式，是垂直拉伸显示，还是上中下对齐
### justify-items：sretch（默认）/start/center/end;(水平方向上的)
### align-items:sretch（默认）/start/center/end;(垂直方向上的)
### place-items是justify-items和align-items的简写；place-items：end start；第一个值对应align-items，第二个值对应justify-items

## justify-content和align-content；指定“每个网格元素的”水平及垂直的分布方式；
### justify-content：sretch（默认）/start/end/center/space-around/space-between/space-evenly;
## align-content:sretch（默认）/start/end/center/space-around/space-between/space-evenly;
### place-content：两个值，第一个为纵向的，第二个为横向的；

## 作用在grid子项上
### grid-column-start:水平方向上占据的起始位置1/2/3/4/5
### grid-column-end：水平方向上占据的结束位置（可用span属性）grid-column-end：span 2;占两个位置
### grid-row-start：垂直方向上占据的起始位置
### grid-row-end：垂直方向上占据的结束位置（可用span属性）
### grid-column：grid-column-start和grid-column-end的缩写grid-column：2(起始位置)/3(结束位置)；
### grid-row：grid-row-start和grid-row-end的缩写
### grid-area：表示当前网格所占用的区域，名字(a1,a2,a3)和位置两种表示方法grid-area:横向起始位置/纵向起始位置/横向结束位置/纵向结束位置
### justify-self：单个网格元素的水平对齐方式
### align-self:单个网格元素的垂直对齐方式
### place-self：align-self和justify-self的缩写;第一个值为纵向，第二个值为横向；


