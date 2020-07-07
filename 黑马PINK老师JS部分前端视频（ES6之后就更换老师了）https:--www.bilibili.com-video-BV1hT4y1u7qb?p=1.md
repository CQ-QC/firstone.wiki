# 基础

# 计算机语言：机器语言，汇编语言，高级语言
# 数据存储单位：位(bit)字节(B) 1B=8b 千(KB) 兆(MB) 吉(GB) 太(TB)
# 历史：布兰登·艾奇(Brendan Eich)1961年-   1995年10天   网景公司LiveScript  后来与Sun合作改名为JavaScript
# ①运行在客户端的脚本语言②脚本语言：不需要编译，运行过程中js解释器逐行来进行解释并执行③也可以基于Node.js技术进行服务器端编程
# JS作用①表单动态校验（JS产生最初目的）②网页特效③基于Node.js技术进行服务器端编程
# 浏览器执行JS简介：浏览器分为两部分  渲染引擎/JS引擎
渲染引擎：用来解析HTML和CSS 俗称内核
JS引擎：也称为JS解释器，用来读取并执行
# JS组成：ECMAScript(JS语法：规定了JS的编程语法和基础核心知识)、DOM(页面文档对象模型)、BOM(浏览器对象模型)
# ①行内：直接写到元素内部②*内嵌式：<script> </script> ③外部js：<script src="my.js"></script>
# 注释：①单行注释//  快捷键：ctrl+/②多行注释：/*  */  快捷键：shift+alt+a③vscode修改快捷键：ctrl+shift+/
# js输入输出语句：①让用户输入prompt() ②弹出警示框alert() ③控制台输出，给程序员测试用的console.log()  F12键
# 变量：用来存储数据的容器  变量的本质是在内存中申请一个用来存储数据的空间  通过名字找到相应的内存
# 变量的使用：①声明（var=variable） var age;②赋值 age=18;③输出 console.log(age);  
# 变量的初始化:声明变量并赋值  var myname='陈QQ';console.log(myname);
# 变量的数据类型：①节省内存空间②js的数据类型只有在程序运行中，根据等号右边数据类型决定③数据类型可变
# 简单数据类型：Number数值型(Js中 前面是0就是八进制/是0x就是十六进制 Number.MAX_VALUE/Number.MIX_VALUE/Infinity无穷大 NaN not a number /isNaN()判断是否为数字)/String字符串型（length/+字符串的拼接）/布尔型boolean/Undefined/Null
# 检测数据类型 typeof    prompt取过来的数据类型为字符串
# 字面量
# 数据类型的转换
## 转换为字符串：①.toString()②String()③加号拼接字符串(隐式转换)：+'';
## 转换为数字型：①parseInt();只能整数，不进位，去单位②parseFloat()；可以小数，去单位③Number()④隐式转换 - * /
## 转换为布尔值：Boolean();除了‘’/0/NaN/null/undefined其他都为true
# 解释性语言/编译型语言（区别：翻译的时间不同）相当于炒菜和火锅
# 标识符（取得名字）/关键字/保留字
# 运算符
# 表达式/返回值
# 递增递减：前置/后置
# 18=='18'；(true)18==='18';(false)
# 逻辑运算符：&&/||/!(用域多个条件判断)  逻辑中断/短路预算
# 赋值运算符：=/+=/

# 流程控制

# 顺序结构/分支结构/循环结构
# 三元表达式？：
数字补0
# switch(){
   case xxx:
   xxx;
   break;
   case xxx:
   xxx;
   break;
   case xxx:
   xxx;
   break;
...
   defult:
   xxx;
}

不顺序执行，直接匹配(===)跳转到相应的地方执行
没有break就不会退出  继续执行
# 循环：for/while/do...while
# 断点调试 f12 sourcse


![](https://s1.ax1x.com/2020/06/29/NhcD5n.png)

# for循环：①可以重复执行某些相同代码②可以重复执行某些不同代码，用计数器③双重for循环④跟次数直接相关的循环
# while循环：①执行条件为条件表达式为真②里面应该有计数器③里面有操作表达式i++，完成计数器的更新，防止死循环
# do{循环体}while(条件表达式)：①先执行一次循环体，循环体必执行一次②循环体力也要有计数器，并且有操作表达式

# continue：退出本次循环/break：退出整个循环
