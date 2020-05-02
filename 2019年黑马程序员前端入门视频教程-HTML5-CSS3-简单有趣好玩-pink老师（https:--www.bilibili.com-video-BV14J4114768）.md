# 截图软件Snipaste的应用（百度网盘）
## 应用方法
![](https://s1.ax1x.com/2020/04/08/GfU5rj.png)

# 图片标签里面alt和title的区别
## alt：替换文本
## title：提示文本

#  锚点链接：一页内跳转
## 首先，给要被点击对象加一个a链接  href=“#名字”
## 其次，跳转到的位置 加一个id=“名字”

# input
##  input的单选按钮，怎么实现单选
## 给每一个选项使用相同的name （复选框checkbox也是）
### <input type="radio" name="sex">女
    <input type="radio" name="sex">男
## name和value是每个表单元素都有的属性值，主要给后台人员使用
## cheacked=“cheacked”初始为被选中状态
## maxlenghth="正整数"  正则表达式
## lable标签：控制作用域
### <lable for="sex">男</lable>
    <input type="radio" name="sex" id="sex">
### lable里的for属性与相关元素的id属性对应

# select下拉菜单
## <select>
     <option>1</option>
     <option>2</option>   
   </select>

# textarea文本域，用于评价，留言等
## <textarea rows="3" cols="20">
   
   </textarea>

# emmet语法
![](https://s1.ax1x.com/2020/04/08/Ghu2rT.png)

# 快速格式化代码

![](https://s1.ax1x.com/2020/04/09/G5T8MT.png)

# 链接伪类选择器
## 顺序a:link/a:visited/a:hover/a:active（love hate/lv宝宝hao）

# focus伪类选择器，一般对于input表单来用，“获得光标”

# 单行文字垂直居中：line-height=height

# 背景图片的应用位置：logo/装饰性的小图片/超大背景图

# 权重叠加-计算权重
## ![](https://s1.ax1x.com/2020/04/09/GIk4Ej.png)

# 表格的细线边框
## border-collapes:collapes;

# border和padding都会影响盒子的大小，为了不影响要剪掉
## 不定义宽度/高度的话padding就不会撑开
## 孩子跟父亲一样宽/高的话  不指定宽/高padding依然撑不开

# 盒子模型水平居中对齐,保证左右外边距为auto就可以
## 盒子有宽度
## margin:0 auto;

# 行内或者行内块级元素想要水平居中：
## text-align：center

# 嵌套块元素垂直外边距塌陷
## 对于两个嵌套关系（父子关系）的块元素，父元素有上边距，同时子元素也有上边距，此时父元素会塌陷较大的外边距值
### 可以为父元素定义上边框
### 可以为父元素定义上内边距
### 可以为父元素添加overflow：hidden；

# 清楚内外边距：清楚浏览器自带的边距
## * {
     margin：0；
     padding：0；
}


# 行内元素为了照顾兼容性，尽量设置左右内外边距，不要设置上下内外边距，但是转换为块级或者行内块就可以了

# 圆角矩形border-radius
  圆形border-radius:50%;
# 盒子阴影box-shadow:**h-shadow v-shadow** blur(模糊距离) spread(阴影的尺寸) color(阴影的颜色)——rgba（0，0，0，.3） inset(内阴影);（默认为outset不用设置）(不占用空间)

# 传统网页布局的3种方式：标准流/普通流/文档流，浮动，定位
## 浮动特性
### 浮动元素会脱离标准流（脱标）：①脱离标准普通流的控制（浮）移动到指定位置，即脱标②浮动的盒子不再保留原先的位置
### 浮动的元素会一行内显示并且元素顶部对齐
### 浮动的元素会具有行内块元素的特性：①行内元素浮动之后，具有行内块元素的特性，设置宽高有效果，不需要转换为行内块元素②如果块级盒子没有设置高度，默认宽度和父级一样宽，但是添加浮动后，它的大小根据内容来决定
## 浮动布局注意点
### 浮动元素经常搭配标准流的父元素使用
### 一个元素浮动了，理论上其他的兄弟元素也要浮动：浮动的盒子只会影响浮动盒子后面的标准流，不会影响前面的标准流
## 父亲不给高度的话，子元素撑不开，——清除浮动
![](https://s1.ax1x.com/2020/04/13/Gvdh7j.png)
### 清除浮动的本质：①清除浮动元素造成的影响②如果父元素有高度则不需要清除浮动③清楚浮动之后，父级就会根据浮动的子盒子自动检测高度。父级有了高度，就不会影响下面的标准流了

## 清除浮动的方法
### 额外标签法，隔墙法，W3C推荐的做法：在浮动元素末尾添加一个空标签<div style="clear:both"></div>(空标签必须是块级元素，不能是行内元素)
### 父级添加overflow属性overflow:hidden/auto/scroll;
### **父级**添加after伪元素 ![](https://s1.ax1x.com/2020/04/13/Gvg8qP.png)
### 父级添加双伪元素![](https://s1.ax1x.com/2020/04/13/GvgORH.png)

# 定位
## 静态定位static（默认）
## 相对定位relative
### 自恋，相对于它自身的原位置来移动
### 主要应用：给绝对定位当爹
## 绝对定位absolute
### 看父亲，以父亲为准，无父亲，或者父亲无定位，都以浏览器为基准
## 固定定位fixed
### 固定在版心右侧位置：①让固定定位的盒子left:50%(走到浏览器可视区的一半位置)②让固定定位的盒子margin-left:版心宽度的一半位置（再走版心宽度一半位置）
## 粘性定位sticky,被认为是相对定位和固定定位的混合
### 以浏览器的可视窗口为参照点移动元素（固定定位的特点）
### 粘性定位占有原先的位置（相对定位的特点）
### 必须添加：top/left/right/bottom 才有效果

## 绝对定位的盒子水平居中，用margin：0 auto；不好用
### left：50%  父容器宽度的一半
### margin-left：自身宽度的一半

## 定位的特殊特性
### 行内元素添加定位后，不需要转换就可以直接设置宽高
### 块级元素添加定位后，如果不给宽度和高度，默认大小由内容撑开，不再独占一行

## 浮动元素不同，只会压住它下面标准流的盒子，不会压住盒子里的文字/图片（文字环绕效果）
## 绝对定位/固定定位才会压住下面标准流的所有内容

# 元素的显示与隐藏
## display显示隐藏
### display：none;隐藏对象（不再占有原来的位置）
### display:block;除了转换为块级元素外，同时还有显示元素的意思
## visibility显示隐藏
### visibility：visible；
### visibility：hidden；（继续占有原位置）
## overflow溢出显示隐藏
### overflow:hidden/visible/scroll/auto

# 精灵图
## 为什么需要精灵图：为了有效地减少服务器接收和发送请求的次数，提高页面的加载速度，出现了CSS精灵技术（CSS Script/CSS 雪碧图）
   核心原理：将网页中一些小背景图像整合到一张大图中，这样服务器只需要一次请求就可以
## 精灵图（sprites）的使用
### 核心：主要针对于背景图片使用，就是把多个小背景图片整合到一张大图中
          这个大图片称为sprites/精灵图/雪碧图
          移动背景图片的位置，用background-position:X轴  Y轴

# CSS三角制作
## 一个盒子，宽高都为0，只给border，通过控制各边的边框颜色就可以，透明色（transparent）,border-left-color:;就是👈的三角
![](https://s1.ax1x.com/2020/04/20/J1rYfP.png)
# 直角三角形的做法：①将左边和下边的边框宽度设为0②上边框的宽度调大
![](https://s1.ax1x.com/2020/04/20/J1rWXF.png)

# cursor：defualt(小白，默认)/pointer（小手）/text（文本）/move（四角）/not-allowed（不许点了）;

# 取消表单的轮廓线  input {outline：none；}
# 阻止拖拽文本域  textarea {resize：none；}  <textarea></textarea>尽量写在一行上，免得有空的区域
# vertical-align设置图片或者表单（行内块元素）和文字垂直对齐baseline(默认 基线)/top/middle/bottom
# 解决图片底部默认空白缝隙问题，原因是：行内块元素会和文字的基线对齐
## ①给图片添加vertical-align(推荐)②将图片转换成块级元素display:block;

# 单行文字溢出省略号显示
## ①显示不开依然强制一行显示 white-space:nowrap;②溢出隐藏 overflow:hidden;③文字用省略号代替超出的部分 text-overflow：ellipsis
# 多行文本溢出用省略号显示①溢出隐藏 overflow:hidden;②文字用省略号代替超出的部分 text-overflow：ellipsis③弹性伸缩盒子模型显示display:-webkit-box④限制在一个块元素显示的文本的行数  -webkit-line-clamp:2;(几行就写几)⑤设置或检索伸缩盒对象的子元素的排列方式 -webkit-box-orient:vertical;
![](https://s1.ax1x.com/2020/04/20/J1a4wq.png)

# margin负值运用：一行好几个盒子都有边框，浮动会排在一起，叠加边框就为双倍，避免的方法是运用margin-left：-XXX；（值为边框的大小）
# 鼠标经过边框换颜色，一般下面的盒子会背压一边不变，解决办法①如果盒子没有定位，则鼠标经过添加相对定位即可②鼠标经过z-index:1;
![](https://s1.ax1x.com/2020/04/20/J1wIRU.png)


# CSS初始化（CSS reset）
## *{margin:0;padding:0}em,i{font-style:normal}li{list-style:none}img{border:0;vertical-align:middle}button{cursor:pointer}a{color:#666;text-decoration:none}a:hover{color:#c81623}button,input{font-family:Microsoft YaHei,Heiti SC,tahoma,arial,Hiragino Sans GB,"\5B8B\4F53",sans-serif}body{-webkit-font-smoothing:antialiased;background-color:#fff;font:12px/1.5 Microsoft YaHei,Heiti SC,tahoma,arial,Hiragino Sans GB,"\5B8B\4F53",sans-serif;color:#666}.hide,.none{display:none}.clearfix:after{visibility:hidden;clear:both;display:block;content:".";height:0}.clearfix{*zoom:1}

# HTML5新增的语义化标签
![](https://s1.ax1x.com/2020/04/20/J12ATe.png)

# HTML5新增的视频标签video
## 各属性
![](https://s1.ax1x.com/2020/04/20/J1hort.png)
## 兼容性问题
![](https://s1.ax1x.com/2020/04/20/J1hIKI.png)

# HTML5新增的音频标签audio
![](https://s1.ax1x.com/2020/04/20/J17yqA.png)

# 新增属性选择器
![](https://s1.ax1x.com/2020/04/20/J1X2Is.png)

# 结构伪类选择器
![](https://s1.ax1x.com/2020/04/20/J1xPPA.png)
## nth-child![](https://s1.ax1x.com/2020/04/20/J1vY4A.png)

# 伪元素选择器：可以帮助用CSS创建新标签元素，不需要html，简化了html结构
## ::before
## ::after
## 注意：
### 通过CSS创建的元素是行内元素
### 新创建的元素在文档树中找不到，所以叫伪元素
### 语法element::before
### before和after必须有content属性
### before在父元素内容的前面创建元素，after在父元素内容的后面插入元素
### 伪元素选择器和标签选择器一样，权重为1
## 使用：①右箭头及鼠标经过：hover遮罩②清除浮动![](https://s1.ax1x.com/2020/04/23/JwDTPK.png)![](https://s1.ax1x.com/2020/04/23/JwrGZR.png)

# CSS3盒子模型
## 以前border和padding都会撑大盒子，只能计算减掉
## CSS3中可以通过box-sizing来指定盒子模型，有2个值：即可指定content-box、boeder-box
## 两种情况①box-sizing：content-box；盒子大小是width+border+padding②box-sizing：border-box；盒子大小为width


# CSS3的其他特性
## 图片变模糊
### cs滤镜filter   filter:blur(5px);模糊处理
## 计算盒子宽度width：calc函数

# CSS3的calc函数
## width:calc(100%-80px);