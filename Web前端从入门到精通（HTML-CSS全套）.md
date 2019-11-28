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
### src:引入图片的地址
### alt：当图片出现问题的时候，会出现一段友好的提示文字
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
align:left,center,right
valign:top,middle,bottom
# 表单标签 ->form,input
## input标签有一个type属性，决定是什么控件

