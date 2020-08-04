# 浏览器弹出输入框，用户可以输入prompt
# 浏览器弹出警示框alert
# 控制台输出,给程序员测试用的console

# 数据类型
## 为什么需要数据类型：不同的数据所需占用的空间不同
## 变量的数据类型：不确定属于哪种数据类型（js的变量数据类型是只有程序在运行过程中，根据等号右边的值来确定的
）
## js是动态语言，变量的数据类型可变
## 简单数据类型：Number(数字/值型)Boolean(布尔值)String(字符串)Undefined(未定义)Null(空)
### Number(数字/值型)：
                     八进制0~7 程序里边数字前面加**0** 表示是八进制
                     十六进制 0~9 a~f   程序里边数字前面加**0x** 表示是16进制
                     数值的最大值 Number.MAX_VALUE
                     数值里面的最小值 Number.MIN_VALUE
                     无穷大Infinity
                     无穷小-Infinity
                     非数字NaN
                     isNaN(x)是用来判断x是否为非数字，false(是数字)true(不是数字)
### String(字符串型)：
                     引号嵌套：外单内双，外双内单
                     字符串转义字符（反斜杠开头）：换行（\n）斜杆（\\）单引号（\'）双引号（\"）tab缩进（\t）空格（\b）
                     检测获取字符串长度length
                     字符串拼接  用：+（只要前面是字符串，后边加什么都是字符型）  变量和字符串相连的口诀：引引加加（删掉数字，变量写加中间）

## 获取变量的数据类型typeof
### prompt取过来的值是字符型
### 字面量

## 数据类型的转换
### 转换为字符串类型：①变量.toString()②String(变量)③隐式转换：利用+''拼接字符串的方法
### 转换为数字型：①parseInt(变量)，得到的**只能是整数**，不四舍五入，可以去掉单位(px)②parseFloat可以转换并保留小数③Number(变量)④利用算数符号 - * /隐式转换
### 转换为布尔型：Boolean(变量) 其中五种：空/0/NaN/null/undefined 为false ,其他值都为true

# Java在家吃菜 JavaScript 吃火锅
# 标识符：指开发人员为变量、属性、函数、参数取的名字（标识符不能是变量名或保留字）
# 关键字：JS本身已经使用了的字，不能再用它们充当变量名，方法名。eg:break、case、catch、continue、default、delete、do、else、finally、if、in、instanceof、new、return、switch、this、throw、try、typeof、var、void、while、with等
# 保留字：预留的关键字，现在还不是，将来会是关键字

# 运算符（operator）:算数运算符、递增和递减运算符、比较运算符、逻辑运算符、赋值运算符
## 算数运算符：加、减、乘、除、取余（%判断是否能整除） 注意：直接用浮点数运算会有问题/不要直接用浮点数进行比较
## 递增和递减运算：a++ ++a
## 比较运算符：==默认转换数据类型  18=='18' true
## 逻辑运算符：与&&  或||  非！   
### 与&&——短路运算（逻辑中断）：左侧可以判断结果右侧就不执行了 （如果表达式1为真则返回表达式2、如果表达式一为假则返回表达式1）
### 或||——短路运算（逻辑中断）：如果表达式1为真则返回表达式1、如果表达式1为假则返回表达式2
## 赋值运算符：a+=5



# JavaScript流程控制：顺序、分支、循环
## 分支：if/switch
### 三元表达式： 条件表达式？表达式1：表达式2
### switch(表达式) {
        case value1:
            执行语句1；
            break；
        case value2：
            执行语句2；
            break；
        ...
        default:
            执行最后的语句；
}      
①表达式的值与case的值进行匹配，没有匹配的就执行default的语句
②不是顺序执行，匹配哪个执行哪个
③开发里面，表达式经常写成变量
④表达式与case的值相匹配的时候要求是全等（===），即值和数据类型都一致
⑤如果执行的case里面没有break,则接着往下执行下一个case

###  switch和if else if的区别：
①switch适合比较确定的值，if else常用于范围判断
②switch执行起来效率更高
③分支比较少用if else，分支比较多用switch

## 循环：循环体、终止条件
### for（初始化变量；条件表达式【终止的条件】；操作表达式【递增或递减，是最后执行的语句】）{//循环体}
### 浏览器断点调试
### 从prompt取过来的数据是字符串，要进行计算要进行转换parseFloat
### 双重for循环
for（初始化变量；条件表达式【终止的条件】；操作表达式【递增或递减，是最后执行的语句】）{
for（初始化变量；条件表达式；操作表达式）{//循环体}
}
①把里面的循环看作是外层循环的语句
②外层循环循环一次，里面的循环执行全部 
打印倒三角案例：
var str='';
for(var i -1;i<=10;i++){
    for(j=i;j<=10;j++){
    str = str + ‘⭐’；
}
str+=‘\n’;
} 
console.log(str);

九九乘法表案例：
var str ='';
for (i=1;i<=9;i++) {
    for(j=1;j<=i;j++) {
    str + ='j' + 'x' + 'i' + '=' + i*j + \t;
}
str + ='\n';
}
console.log(str);

### while循环：
while(){
   循环体；
}
①循环体里面有计数器
②里面也有操作表达式，防止死循环

### do while循环
do {
   //循环体
   计数器
}while(条件语句)
①循环体至少执行一次 

### continue：跳出本次循环，继续下一次循环
### break：跳出整个循环


# 数组：一组数据的集合，存储在单个变量下的优雅方式
## 创建数组：①利用new关键字创建数字： var arr = new Array();(创建一个空数组)
           ②利用数组字面量创建数组（常用）： var arr=[];
           ③数组里面的元素一定用，隔开
##  数组的索引（下标），即数组元素的获取 ， 数组下标从0开始
    数组的长度 arr.length 动态监控数组里面元素的个数 
## 数组中新增元素：①修来length长度②修改索引号，增加数组元素
## 翻转数组:将数组['red','green','blue','pink','purple']的内容反过来存放①声明一个新数组 newArr ②把旧数组索引号第4个（arr.length-1）取过来,给新数组索引号第0个元素（newArr.length）③采取递减的方式i--
代码：
var arr = ['red','green','blue','pink','purple'];
var newArr = [];
for (var i = arr.length - 1;i>=0;i--) {
     newArr[newArr.length]=arr[i]
}
console.log(newArr);
## 如何交换两个变量a,b的值：首先把a的值给‘临时变量’，然后把b的值给a，最后把‘临时变量’的值给b

## 冒泡排序：数组里的数据进行排序，核心原理是一次比较两个元素，顺序不对就交换 ，一轮下来把最大的归位，几位数就进行几轮比较，两层for循环，外层for循环管躺数=元素的个数-1(arr.length-1)，内循环管交换次数，次数为长度-趟数-1（arr.length-i-1）;函数体为：交换值
代码：
var arr = [5,4,3,2,1];
for (var i = 0;i<=arr.length-1,i++){
    for (var j = 0;j<=arr.length-i-1,j++){
       if(arr[j]>arr[j+1]){
           var temp=arr[j];
           arr[j]=arr[j+1];
           arr[j+1]=temp;
}
}
}
console.log(arr);

# 函数：封装了一段可以重复利用的代码段
## 声明函数 
function 函数名(形参1，形参2...) { 
     函数体
}
### 注意：①函数是做某件事情，函数名一般为动词②函数不调用自己不执行
## 调用函数   函数名(实参1，实参2...); 通过函数名来进行函数体代码
## 形参与实参个数一致，正常输出；实参个数多于形参的个数，会取到形参的个数；实参的个数小于形参的个数，形参可以看成不用声明的变量，即undefined,最终结果是NaN
## 函数函数返回值格式，return语句，只要函数遇到return 就把后面的结果 返回给函数的调用者  函数名()=return 后面的结果  ；实际开发里面，经常用一个变量来接收函数的返回结果，更简便
### 函数返回值的注意事项：①return中止函数，后面的代码不被执行②return只能返回一个值，返回的结果为最后一个值，返回多个值可以用数组③无return返回值则返回的是undefined
## break，continue，return的区别：①break结束当前的循环体②continue：跳出本次循环，继续执行下次循环③return：不仅可以退出循环，还能够返回return语句中的值，同时还能结束当前函数体内的代码

## 函数中arguments的使用，存储用户传过来的所有实参，定义则不需要形参， 以为数组的形式展示，①具有数组的length②按照索引的方式进行存储③没有真正数组的一些方法，如pop() push()等等  
## 函数的另外一种声明方式：函数表达式（匿名函数）
var 变量名=function（）{}


# 作用域（目的是提高程序的可靠性，更重要的是减少命名冲突）：全局作用域/局部作用域（在函数内部就是局部作用域，函数作用域）

# 变量的作用域：全局变量/局部变量
*如果在函数内部  没有声明  直接赋值的变量也属于全局变量/函数的形参也可以看成是局部变量
## 从执行效率看全局变量和局部变量：①全局变量  只有浏览器关闭的时候才会销毁，比较占内存资源②局部变量  是当程序执行完毕就会销毁，比较节约内存资源
## js中没有块级作用域，es6的时候新增的块级作用域，块级作用域  {}

#作用域链（就近原则）：内部函数访问外部函数的变量时，采用的是链式查找的方式来决定取哪个值，这种结构的作用域  

# 预解析
## js引擎运行js分为两步：预解析  代码执行   ① 预解析：js引擎会把js里面所有的var 还有 function 提升到当前作用域的最前面  ② 代码执行：按照代码的书写顺序从上往下执行 
## 预解析分为：变量预解析（变量提升）/函数预解析（函数提升）①变量提升  就是把所有变量声明提升到（当前的作用域）最前面  不提升赋值操作②函数提升  就是将所有的函数声明提到最前面  但是不调用函数  
## 函数表达式 调用必须写在函数表达式下面

# var a=b=c=9相当于var a=9,b=9,c=9(b和c没有声明，没有声明直接赋值就相当于全局变量)

# 对象：一个具体的事物，JS中对象是一组无序的相关**属性**和**方法**的集合，所有的事物都是对象，例如字符串，数值，数组
## 属性：事物的特征，在对象中用属性来表示（常用名词）
## 方法：事物的行为，在对象中用方法来表示（常用动词）

# 为什么需要对象：结构更清晰，更强大
# 创建对象（object）的三种方法:①利用字面量创建对象：就是花括号{}里面包含了表达这个具体事物（对象）的属性和方法 
eg: 
var obj={
    uname:'张三丰', 
    age: 18,
    sex: '男'，
    sayHi:function(){
        console.log('hi~');
}   
}①里面的属性或者方法我们采用键值对的形式 键 属性名 ： 值 属性值
②调用对象的属性采用 
a:对象名.属性名 的方式 console.log(obj.uname)
b:对象名['属性名']  console.log（obj['sex']）
c:调用对象的方法 sayHi  对象名.方法名()  obj.sayHi()  千万记得小括号
 
“变量”和“属性”的区别：①变量：单独声明并赋值 使用的时候直接写变量名 单独存在    ②属性：在对象里面的  不需要声明  使用的时候必须要调用  即：对象.属性
“函数”和“方法”的区别：①函数是单独声明并调用的 ②方法在对象里面  调用也要用到对象名


②利用new Object创建对象
var obj = new Object();
obj.uname='张三丰';
obj.age=18;
obj.sex='男'；
obj.sayHi=function(){
    console.log('hi~')
}  
a：利用 = 赋值的方法  添加对象的属性和方法
b：每个属性和方法之间用 ； 结束
c:调用 console.log(obj.uname)/console.log(obj[''sex'])/obj.sayHi()

③利用构造函数创建对象:因为前面两个那种方式一次只能创建一个对象，如果想要很多的属性和方法是大量相同的话，只能可以利用函数的方法 重复这些相同的代码，把这个函数称为构造函数，因为这个函数里面封装的是对象，而不是普通的代码，它就是把我们对象里面一些相同的属性和方法抽象出来封装到函数里面

创建-->
function 构造函数名（）{
   this.属性=值；
   this.方法=function(){}
}
调用-->  new 构造函数名（）；
eg：
function Star(uname,age,sex){
    this.uname=uname;
    this.age=age;
    this.sex=sex;
    this.sing=function(){}
}
var ldh=new Star('刘德华',18,'男')；//调用函数返回的是一个对象
console.log(ldh.name);console.log(ldh['sex'])

a:构造函数的名字首字母要大写
b:构造函数不需要return就可以返回结果
c:调用构造函数必须使用new
d:只要new Star()调用函数就创建一个对象
e:属性和方法前面必须添加this


# new关键字执行时会做的四件事①在内存中创建一个新的空对象②让this指向这个新的对象③执行构造函数里面的代码，给这个新的对象添加属性和方法④返回这个新对象（所以构造函数不用return）

# 遍历对象佛for  in
for(变量in对象){

}
eg：
for (var k in obj){
   console.log(k);//k 变量输出  得到的是 属性名
   console.log(obj[k]);//obj[k]得到的是属性值
}
用for in 遍历习惯用k 或者key

# 变量、属性、函数、方法的区别
## 变量和属性相同的地方是：它们都是用来存储数据的
## 变量和属性不同的地方是：
变量-单独声明并赋值  使用的时候直接写变量名  单独存在 
 属性-在对象里面的 不需要声明 使用的时候必须是 对象.属性 
## 函数和方法的相同点：都是实现某种功能  
## 函数与方法的不同：
函数-单独声明  并且调用的  函数名（）  单独存在
方法-在对象里面  调用的时候  对象名.方法（）


JavaScript中的对象分为3种：自定义对象/内置对象/浏览器对象
# 内置对象：JS语言自带的一些对象，供开发者使用，并提供一些常用的或者最基本的必要的功能（属性和法方法）
# 查文档MDN的方法：①功能②参数③返回值④写demo测试
# Math对象：数学对象，不是构造函数，不需要new来调用，直接使用属性和方法就行  Math.PI  Math.max()  绝对值Math.abs() 取整 ①往下取：Math.floor() ②往上取Math.ceil () ③四舍五入Math.round()  .5特殊  往大了取
## 随机数方法  random() 功能：返回一个随机的小数  0 <=x <1

# Date() 式构造函数  必须用new
var date=new Date();①没有参数，返回系统当前时间②参数  数字型2019，10，01或者是 **字符串型** ‘2019-10-1 8：8：8'  返回的就是输入的时间
## 日期格式化  获取当前年:date.getFullYear()  返回月份，小一个月 要加一getMonth()+1  返回几号date.getDate()  返回周几 周一为1，周六为6，周日为0，date.getDay()  返回时：date.getHours()  返回分：date.getMinutes()  返回秒：date.getSeconds()
## 获得总毫秒数(时间戳)距离1970年1月1号
①valueOf()/getTime()
date.valueOf():意思是现在的时间 距离1970年1月1号 总的毫秒数
date.getTime():意思是现在的时间 距离1970年1月1号 总的毫秒数
②最常用的+new Date() 括号为空，不为空
③Date.now()  H5新增的

例子：写一个当前日期，比如2020年7月21日星期三
var date=new Date();
var year=date.getFullYear();
var month=date.getMonth()+1;
var dates=date.getDate();
var arr=['星期日','星期一','星期二','星期三','星期四','星期五','星期六'];
var day=arr[date.getDay()];
console.log('今天是: ' + year + '年' + month + '月' + dates + '日' + day)；

## 倒计时案例
核心算法：①截止时间-现在时间=剩余时间，即倒计时，但是不能用时分秒相减②用时间戳做，截至时间的时间戳-现在时间的时间戳=中间间隔的时间戳③将中间隔的时间戳的毫秒数换算成天，时，分，秒![](https://s1.ax1x.com/2020/06/07/t2xvpq.png)

function countDown(time){
   var nowTime=+new Date();//返回当前时间总的毫秒数
   var inputTime=+new Date(time);//返回用户输入时间总的毫秒数
   var times=(inputTime-nowTime)/1000;毫秒除以1000换算成剩余时间总的秒数
   var d=parseInt(times/60/60/24);//天
   d=d<10?'0'+d:d;
   var h=parseInt(times/60/60%24);//时
   h=h<10?'0'+h:h;
   var m=parseInt(times/60%60);//分
   m=m<10?'0'+m:m;
   var s=parseInt(times%60);//当前秒
   s=s<10?'0'+s:s;
   return d+'天'+h+'时'+m+'分'+s+'秒';
}
console.log(countDown('2019-5-1 18:00:00'));

例子：封装一个函数返回当前的时分秒 格式 08：08：08
function getTimer(){
   var time=new Date();
   var h = time.getHours();
   h = h < 10 ? '0' + h : h;
   var m = time.getMinutes();
   m = m < 10 ? '0' + m : m;
   var s = time.getSeconds();
   s = s < 10 ? '0' + s : s;
   return h + ':' + m + ':' + s;
}

# 数组

## 创建数组的两种方式①利用数组字面量 var arr=[];②利用 new Array()  var arr1=new Array()

## 检测是否为数组①运算符instanceof   arr instanceof Array  ②Array.isArray()


## 添加删除数组元素的方法
1.push() 在数组的末尾 添加一个或多个数组元素   
var arr=[1,2,3];
arr.push(4,'字符串')
①push 可以给数组追加新的元素
②push()参数直接写 数组元素就可以
③返回值为新数组的长度
④原数组也会有相应的变化
2.unshift  在数组的开头 添加一个或多个数组元素
3.pop() 可以删除数组的最后一个元素，返回值为所删除的元素
4.shift() 删除数组里面第一个元素，返回值为所删除的元素

案例：筛选数组，工资数组，[1500,1200,2000,2100,1800],工资超过2000的删除，剩下的放到新数组里
var arr=[1500,1200,2000,2100,1800];
var newArr=[];
for(var i=0,i<arr.length;i++){
  if(arr[i]<2000){
    //newArr[newArr.length]=arr[i];
    newArr.push(arr[i]);
}
}
console.log(newArr);

## 数组排序
1.翻转数组 reverse
var arr=['pink','red','blue'];
arr.reverse();
console.log(arr);
2.数组排序（冒泡排序）sort()
var arr=[13,4,77,1,7];
arr.sort(function(a,b){
   return a-b;//升序
   return b-a;//降序
});
console.log(arr);

## 数组索引（返回数组索引号）的方法
1.indexOf(数组元素)，如果数组元素在数组里面重复出现，只返回第一个满足条件的索引号，如果没有，则返回-1
2.lastindexOf(),从后边开始查找，索引号顺序不变

案例：数组去重（重点案例）
一个数组里面['c','a','z','a','x','a','x','c','b'],要求去除数组里面重复的元素
①目标：把旧数组里面不重复的元素选取出来放到新数组中，重复的元素只保留一个，放到新数组中去重
②核心原理：遍历旧数组，拿着旧数组元素去查询新数组，如果该元素在新数组里面没有，就添加到新数组，否则不添加
③怎么知道元素是否存在？利用新数组。indexOf(数组元素)，如果返回的是-1就是新数组里面没有

function unique(arr){
   var newArr=[];
   for(var i=0,i<arr.length,i++){
      if(newArr.indexOf(arr[i])===-1){
         newArr.push(arr[i]);
}
}
return newArr;
}
var demo=unique(['c','a','z','a','x','a','x','c','b']);
console.log(demo);

## 数组转换为字符串
1.toString()将数组转换为字符串
var arr=[1,2,3];
console.log(arr.toString());//结果：1,2,3
2.join(分隔符)  分隔符：-/&/
var arr1=['green','blue','pink'];
console.log(arr1.join('-'));//结果：green-blue-pink

## concat()
## slice()
## splice()

# 字符串
## 基本包装类型：将简单数据类型包装成复杂数据类型
## 字符串不可变：看起来变了，其实只是地址变了，新开辟了一个内存空间
## 根据字符返回位置：indexOf('要查找的元素',[起始位置])

案例：查找字符串'abcoefoxyozzopp'中所有o出现的位置以及次数
①核心算法：先查找第一个o出现的位置
②然后只要indexOf返回的结果不是-1，就继续往后查找
③因为indexOf只能查找到第一个出现的元素的位置，所以后面的查找，利用上一个查找到的索引+1作为其实位置继续查找就可以了

var str="abcoefoxyozzopp";
var index=str.indexOf('o');
var num=0;
while(index!=-1){
   console.log(index);
   num++;
   index=str.indexOf('o',index+1);
}
console.log('o出现的次数是：'+num)；

## 根据位置返回字符
1.charAt(index)根据位置返回字符
var str='andy';
console.log(str.charAt(3));//结果为y
2.charCodeAt(index)  返回值为所在位置的ASCII值，目的：判断用户按了哪个键
3.str[index]  HTML5支持

案例：判断一个字符串'abcoefoxyozzopp'中出现次数最多的字符，并统计其次数

①核心算法：利用charAt()遍历这个字符串
②把每个字符都存储给对象，如果对象没有该属性，就为1，如果存在了就+1
③遍历对象，得到最大值和该字符
1.得到每个元素的个数
var str='abcoefoxyozzopp'; 
var o={};//给一个空对象
for(var i=0;i<str.length;i++){
   var chars=str.charAt(i);     //chars是字符串的每一个字符
   if(o[chars]){          //o[chars]得到的是属性值，判断o里面是否存在这个属性
     o[chars]++；         //存在就叠加，得到每个元素的个数
}else{
     o[chars]=1；         //一开始里面不存在的话，判断就给个1}
}
console.log(o);
2.遍历对象
var max=0;
var ch='';
for(k in o){
     //k得到的是属性名
     //o[k]得到的是属性值
     if(o[k]>max){
        max=o[k];
        ch=k;
}
}
console.log(max);//得到最大的次数
console.log('最多的字符是：'+ch)；//得到最大次数的属性k

## 字符串的操作方法
concat()连接上两个或者多个字符串，等效于+
substr('截取的起始位置','截取几个字符')
slice()
substring()

## 替换字符串replace('被替换的字符','替换成的字符')
只是替换第一个字符
替换所有的方法：'abcoefoxyozzopp'
var str='abcoefoxyozzopp'；
while(str.indexOf('o')!=-1){
   str=str.replace('o','*');
}
console.log(str)
## 字符转换为数组 split('分隔符')//分隔符取决于字符串是用什么符号分隔开的
join是把数组转换为字符串
var str='red,pink,blue';
console.log(str.split(','));

## toUpperCase()转换大写/toLowerCase()转换小写

# 简单数据类型/复杂数据类型
## 简单数据类型（基本数据类型/值类型） 
string number boolean undefined null(返回的是一个空对象 object) 如果有个变量我们以后打算存储为对象，暂时没想好放啥，就用null
## 复杂数据类型（引用类型） 通过new关键字创建的对象（系统对象，自定义对象）如：Object Array Date

 
# 堆/栈
## 栈：简单数据类型存放在栈里，里面直接开辟数据空间，存储的是值
## 堆：复杂数据类型存放在堆里，首先在栈里存放地址（十六进制），然后地址指向堆里面的数据


# Web APIs
①与JavaScript 语法阶段的关联性  ②什么是API ③什么是Web API

## JS的组成：[ECMAScript]+[DOM页面文档对象模型+BOM浏览器对象模型]  [ECMAScript]就是JavaScript   [DOM+BOM]就是Web APIs
JavaScript阶段学的是基础的语法 为后面的课程做准备  
Web APIs 是JavaScript的应用  主要学习页面的交互 

# DOM
## DOM简介：文档对象模型（Document ObjectModel,简称DOM），是W3C阻止推荐的处理可扩展标记语言（HTML或者XML）的标准编程接口，可以改变网页的内容，结构和样式
## DOM树
文档：一个页面就是一个文档，DOM中使用document表示
元素：页面中的所有标签都是元素，DOM中使用element表示
节点：网页中的所有内容都是节点（标签、属性、文本、注释等），DOM中使用node表示
DOM把以上内容都看作是对象
## 如何获取网页元素：
①根据ID获取
document.getElementBYId('id名')  参数是大小写敏感的字符串 返回的是一个元素对象
console.dir() 打印的是我们返回元素的对象 更好的查看里面的属性和方法
②根据标签名获取
使用getElementsByTagName()方法可以返回带有指定标签名的对象的集合 返回的是获取过来的元素对象的集合 以伪数组的形式（有长度，有索引号）存储的  eg：console.log(lis[0]); 
如果要依次打印所有的元素对象 则要遍历   得到的元素对象是动态的
element.getElementsByTagName() 可以得到这个元素里面的某些标签
doucument.getElementsByClassName('类名'); 根据类名获取某些元素的集合
③通过HTML5新增的方法获取
doucument.querySelector('选择器');返回指定选择器的第一个元素对象 切记选择器要加符号
doucument.querySelectorAll('选择器');返回指定选择器的所有的元素
eg：doucument.querySelector('.box');/doucument.querySelector('#nav');/doucument.querySelector('li');
④特殊元素获取（body/html）
document.body;
document.documentElement;

## 事件基础：触发响应的机制
//点击一个按钮，弹出对话框
1.事件是有三部分组成：  事件源  事件类型  事件处理程序   我们也称为事件三要素
①事件源  事件被触发的对象  谁  按钮
var btn=document.getElementById('btn');
②事件类型  如何触发  什么事件  比如鼠标点击(onclick) 还是鼠标经过  还是键盘按下
③事件处理程序  通过一个函数赋值的方式 完成
btn.onclick = function(){
   alert('点秋香')；
} 

执行时间的步骤
①获取事件源
②注册事件（绑定事件） 鼠标点击左键onclick  鼠标经过触发onmouseover  鼠标离开触发onmouseout  获得鼠标焦点触发onfocus  失去鼠标焦点触发onblur  鼠标移动触发onmousemove  鼠标弹起触发onmouseup  鼠标按下触发onmousedown
③添加事件处理程序（采取函数赋值形式）

## 操作元素
改变元素的内容
element.innerText = 不识别html标签  非标准  去除空格和换行
element.innerHtml = 识别html标签 W3C标准  保留空格和换行
元素可以不用添加事件 直接获取赋值 
src、href/id、alt、title 

案例：分时显示不同的图片，显示不同的问候语
思路①根据系统不同时间来判断的，所以需要用到日期内置对象对象
②利用多分支语句来设置不同的图片
③需要一个图片，并且根据时间修改图片，就需要用到操作元素SRC属性
④需要一个div元素  显示不同的问候语，修改元素内容即可

<img src='images/s.gif' alt="">
<div>上午好</div>
<script>
   ①获取元素
   var img = document.getselector('img');
   var div = document.getselector('div');
   ②得到当前的小时数
   var date = new Date();  内置对象
   var h = date.getHours();
   ③判断小时数 改变图片和文字信息
   if(h < 12){
       img.src='images/s.gif';
       div.innerHtml = '亲，上午好，好好写代码'
}else if(h < 18 ){
        img.src='images/x.gif';
        div.innerHtml = '亲，下午好，好好写代码'
}else{
        img.src='images/wan.gif';
        div.innerHtml = '亲，晚午好，好好写代码'       
}
</script>


## 表单元素的属性操作：type、value、cheaked、selected、disabled 
<button>按钮</button>
<input type="text" value="输入内容"></input>
<script>
   ①获取元素
   var btn = document.querySelector('button');
   var input = document.querySelector('input');
   ②注册事件  处理程序
   btn.onclick = function(){
       input.value = '被点击了';
   如果想要某个表单被禁用  不能点击(disabled)
   btn.disabled = true;/this.disabled = true;(this指向的是事件函数的调用者)
}
</script>

案例：仿京东显示密码 点击按钮将密码框切换为文本框，并且可以查看密码明文
①核心思路：点击眼睛按钮 把密码框类型更改为文本框 就可以看见里面的密码 
②一个按钮两个状态  点击一次 切换为文本框  继续点击一次切换为密码框
③算法：利用一个flag变量  来判断flag的值  如果是1 就切换为文本框 flag设置为0 如果是0 就切换为密码框  flag设置为1 

以后遇到按钮点多次变化的时候 都用flag变量控制

<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .box {
        position: relative;
        width: 400px;
        border-bottom: 1px solid #ccc;
        margin: 100px auto;
      }
      .box input {
        width: 370px;
        height: 30px;
        border: 0;
        outline: none;
      }
      .box img {
        position: absolute;
        top: 10px;
        right: 10px;
        width: 24px;
      }
    </style>
  </head>
  <body>
    <div class="box">
      <label for="">
        <img src="images/closeeyes.png" alt="" id="eye" />
      </label>
      <input type="password" name="" id="pwd" />
    </div>
    <script>
      //1.获取元素
      var eye = document.getElementById("eye");
      var pwd = document.getElementById("pwd");
      //2.注册事件 处理程序
      var flag = 0;
      eye.onclick = function () {
        if (flag == 0) {
          pwd.type = "text";
          eye.src = "images/openeyes.png";
          flag = 1;
        } else {
          pwd.type = "password";
          eye.src = "images/closeeyes.png";
          flag = 0;
        }
      };
    </script>
  </body>
</html>

## 样式属性操作：通过JS修改元素的大小、颜色、位置等样式
1.element.style  行内样式操作
①JS里面的样式采取驼峰命名法 比如：fontSize、backgroundColor
②JS修改style样式操作，产生的是行内样式 css权重比较高
2.element.className 类样式操作
①如果样式比较多，可以采用操作类名方式来更改元素样式
②class因为是个保留字，因此使用className来操作元素类名属性
③className会直接更改元素的类名，会覆盖原有的类名
④如果想要保留原来的类名，把原有类名一起写上，中间加一个空格（多类名选择器）

案例：淘宝点击关闭二维码 当鼠标点击二维码关闭按钮的时候 则关闭整个二维码
核心思路：①利用样式的显示和隐藏完成 display:none;隐藏元素 display:block；显示元素而②点击按钮  让这个二维码隐藏起来即可

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .box {
        position: relative;
        width: 74px;
        height: 88px;
        border: 1px solid #ccc;
        margin: 100px auto;
        font-size: 12px;
        text-align: center;
        color: #f40;
      }
      .box img {
        width: 60px;
        margin-top: 5px;
      }
      .close-btn {
        position: absolute;
        top: -1px;
        left: -16px;
        width: 14px;
        height: 14px;
        border: 1px solid #ccc;
        line-height: 14px;
        font-family: Arial, Helvetica, sans-serif;
        cursor: pointer;
      }
    </style>
  </head>
  <body>
    <div class="box">
      淘宝二维码
      <img src="images/taobao.png" alt="" />
      <i class="close-btn">x</i>
    </div>
    <script>
      var btn = document.querySelector(".close-btn");
      var box = document.querySelector(".box");
      btn.onclick = function () {
        box.style.display = "none";
      };
    </script>
  </body>
</html>


案例：循环精灵背景 可以利用for循环设置一组元素的精灵背景图
①首先精灵图图片排列有规律
②核心思路：利用for循环 修改精灵图片的背景位置 background-position
③剩下就是考验你的数学功底
④让循环里面的i索引号*44 就是每个图片的y坐标
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .box {
        width: 250px;
        margin: 100px auto;
      }
      .box li {
        float: left;
        width: 24px;
        height: 24px;
        background-color: pink;
        margin: 15px;
      }
    </style>
  </head>
  <body>
    <div class="box">
      <ul>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
      </ul>
    </div>
    <script>
      var lis = document.querySelectorAll("li");
      for (var i = 0; i < lis.length; i++) {
        var index = i * 44;
        lis[i].style.backgroungPosition = "0 -" + index + "px";
        //0为横坐标； -'+ index +'px是纵坐标
      }
    </script>
  </body>
</html>


案例：显示/隐藏文本框里面的内容
当鼠标点击文本框时，里面的默认文字隐藏，当鼠标离开文本框时，里面的文字显示

分析：①首先表单需要两个新事件，获得焦点onfocus 失去焦点onblur
②如果获得了焦点，判断表单内容是否为默认文字，如果是默认文字，就清空表单内容
③如果失去焦点，判断表单内容时候为空，如果为空，则表单内容恢复为默认文字
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      input {
        color: #999;
      }
    </style>
  </head>
  <body>
    <input type="text" value="手机" />
    <script>
      var text = document.querySelector("input");
      text.onfocus = function () {
        if (this.value === "手机") {
          this.value = "";
        }
        //获得焦点，需要把文本框输入的文字变黑
        this.style.color = "#333";
      };
      text.onblur = function () {
        if (this.value === "") {
          this.value = "手机";
        }
        //失去焦点，需要把文本框输入的文字变灰
        this.style.color = "#999";
      };
    </script>
  </body>
</html>

注：如果要修改的样式比较少或者功能简单的时候，使用element.style获得来修改元素样式，如果样式比较多，功能比较复杂，就用类名element.className来操作
在style里面写好 变化后的样式.change
再让当前元素的类名改为change
this.className = 'change';


案例：密码框格式提示错误信息
如果用户离开密码框，里面输入的个数不是6~16，则提示错误信息，否则提示正确信息

案例分析：①首先判断的事件是表单失去焦点onblur
②如果输入正确，则提示正确的信息，颜色为绿色小图标变化
③如果输入不是6~16位 则提示错误信息 颜色为红色小图标变化
④因为里面变化样式比较多，我们采用className样式修改
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      div {
        width: 600px;
        margin: 100px auto;
      }
      .message {
        display: inline-block;
        font-size: 12px;
        color: #999;
        background: url(images/mess.png) no-repeat left center;
        padding-left: 20px;
      }
      .wrong {
        color: red;
        background-image: url(images/wrong.png);
      }
      .right {
        color: green;
        background-image: url(images/right.png);
      }
    </style>
  </head>
  <body>
    <div class="register">
      <input type="password" class="ipt" />
      <p class="message">请输入6~16位密码</p>
    </div>
    <script>
      var ipt = document.querySelector(".ipt");
      var message = document.querySelector(".message");
      ipt.onblur = function () {
        //根据表单里面值得长度判断，ipt.value.length
        if (this.value.length < 6 || this.value.length > 16) {
          message.claaName = "message wrong";
          message.innerHTML = "您输入的位数不对要求6~16位";
        } else {
          message.claaName = "message right";
          message.innerHTML = "您输入的正确";
        }
      };
    </script>
  </body>
</html>

排他思想：如果有同一组元素，我们想要某一元素实现某种样式，需要用到循环的排他思想算法①所有元素全部清楚样式（干掉其他人）②给当前元素设置样式（留下我自己）③注意顺序不能颠倒，首先干掉其他人，再设置自己
案例：多按钮点击事件
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <button>按钮1</button>
    <button>按钮2</button>
    <button>按钮3</button>
    <button>按钮4</button>
    <button>按钮5</button>
    <script>
      //获取所有按钮元素
      var btns = document.getElementsByTagName("button");
      for (var i = 0; i < btns.length; i++) {
        btns[i].onclick = function () {
          //①我们先把所有的按钮背景颜色去掉
          for (i = 0; i < btns.length; i++) {
            btns[i].style.backgroundColor = "";
          }
          //②然后再让当前的被点击元素背景色改为粉色
          this.style.backgroundColor = "pink";
        };
      }
    </script>
  </body>
</html>

案例：百度换肤
案例分析：①这个案例练习的是给一组元素注册事件②给4个小图片利用循环注册点击事件③当我们点击了这个图片，让我们页面背景改成当前的图片④核心算法：把当前图片的src路径取过来，给body做为背景即可
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      * {
        margin: 0;
        padding: 0;
      }
      body {
        background: url(images/i.jpg) no-repeat center top;
      }
      li {
        list-style: none;
      }
      .baidu {
        overflow: hidden;
        margin: 100px auto;
        background-color: #fff;
        width: 410px;
        padding-top: 3px;
      }
      .baidu img {
        width: 100px;
      }
    </style>
  </head>
  <body>
    <ul class="baidu">
      <li><img src="images/1.jpg" /></li>
      <li><img src="images/2.jpg" /></li>
      <li><img src="images/3.jpg" /></li>
      <li><img src="images/4.jpg" /></li>
    </ul>
    <script>
      var imgs = document.querySelector(".baidu").querySelectorAll("img");
      for (var i = 0; i < imges.length; i++) {
        imgs[i].onclick = function () {
          document.body.style.backgroungImage = "url(" + this.src + ")";
        };
      }
    </script>
  </body>
</html>

案例：表格隔行变色
案例分析：①用到新的鼠标事件 鼠标经过onmouseover 鼠标离开 onmouseout②核心思路：鼠标经过tr行，当前的行便背景颜色，鼠标离开去掉当前行的背景颜色③注意：第一行（thead里面的行）不需要变颜色，因此我们获取的是tbody里面的行
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      table {
        width: 800px;
        margin: 100px anto;
        text-align: center;
        border-collapse: collapse;
        font-size: 14px;
      }
      thead tr {
        height: 30px;
        background-color: skyblue;
      }
      tbody tr {
        height: 30px;
      }
      tbody td {
        border-bottom: 1px solid #d7d7d7;
        font-size: 12px;
        color: blue;
      }
      .bg {
        background-color: pink;
      }
    </style>
  </head>
  <body>
    <table>
      <thead>
        <tr>
          <th>代码</th>
          <th>名称</th>
          <th>最新公布净值</th>
          <th>累计净值</th>
          <th>前单位净值</th>
          <th>净值增长率</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>003526</td>
          <td>浓荫金穗3个月定期开放债券</td>
          <td>1.075</td>
          <td>1.079</td>
          <td>1.074</td>
          <td>+0.047%</td>
        </tr>
        <tr>
          <td>003526</td>
          <td>浓荫金穗3个月定期开放债券</td>
          <td>1.075</td>
          <td>1.079</td>
          <td>1.074</td>
          <td>+0.047%</td>
        </tr>
        <tr>
          <td>003526</td>
          <td>浓荫金穗3个月定期开放债券</td>
          <td>1.075</td>
          <td>1.079</td>
          <td>1.074</td>
          <td>+0.047%</td>
        </tr>
        <tr>
          <td>003526</td>
          <td>浓荫金穗3个月定期开放债券</td>
          <td>1.075</td>
          <td>1.079</td>
          <td>1.074</td>
          <td>+0.047%</td>
        </tr>
        <tr>
          <td>003526</td>
          <td>浓荫金穗3个月定期开放债券</td>
          <td>1.075</td>
          <td>1.079</td>
          <td>1.074</td>
          <td>+0.047%</td>
        </tr>
        <tr>
          <td>003526</td>
          <td>浓荫金穗3个月定期开放债券</td>
          <td>1.075</td>
          <td>1.079</td>
          <td>1.074</td>
          <td>+0.047%</td>
        </tr>
      </tbody>
    </table>
    <script>
      //获取元素  获取的是tbody里面所有的行
      var trs = document.querySelector("tbody").querySelectorAll("tr");
      //利用循环注册事件
      for (i = 0; i < trs.length; i++) {
        trs[i].onmouseover = function () {
          this.className = "bg";
        };
        trs[i].onmouseout = function () {
          this.className = "";
        };
      }
    </script>
  </body>
</html>

案例：表单全选取消全选案例
业务需求：①点击上面全选复选框，下面所有的复选框都选中（全选）②再次点击全选复选框，下面所有的复选框都不选中（取消全选）③如果小面复选框全部选中，上面的全选按钮就自动选中④如果下面的复选框有一个没有选中，上面的全选按钮就不选中⑤所有的复选框一开始默认都是没选中状态
案例分析：①全选和取消全选的做法：让下面所有复选框的cheaked属性（选中状态） 跟随上面的全选按钮来走即可②下面复选框需要全部选中，上面全选才能选中做法：给下面所有复选框都绑定点击事件，每次点击，都要循环查看下面的所有复选框是否有没选中的，如果有一个没选中的，上面的全选就不变选中
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <div class="wrap">
      <table>
        <thead>
          <tr>
            <th>
              <input type="checkbox" id="j_cbAll" />
            </th>
            <th>商品</th>
            <th>价钱</th>
          </tr>
        </thead>
        <tbody id="j_tb">
          <tr>
            <td>
              <input type="checkbox" />
            </td>
            <td>ipone8</td>
            <td>8000</td>
          </tr>
          <tr>
            <td>
              <input type="checkbox" />
            </td>
            <td>ipone8</td>
            <td>8000</td>
          </tr>
          <tr>
            <td>
              <input type="checkbox" />
            </td>
            <td>ipone8</td>
            <td>8000</td>
          </tr>
          <tr>
            <td>
              <input type="checkbox" />
            </td>
            <td>ipone8</td>
            <td>8000</td>
          </tr>
        </tbody>
      </table>
    </div>
    <script>
      //：①全选和取消全选的做法：让下面所有复选框的cheaked属性（选中状态） 跟随上面的全选按钮来走即可
      var j_cbAll = document.getElementById("j_cbAll"); //上面的全选按钮
      var j_tbs = document.getElementById("j_tb").getElementsByTagName("input"); //下面的所有复选框
      //注册事件
      j_cbAll.onclick = function () {
        //this.checked它可以得到当前复选框的选中状态，如果是true就是选中，如果是false就是没选中
        for (var i = 0; i < j_tbs.length; i++) {
          j_tbs[i].checked = this.checked;
        }
      };
      //②下面复选框需要全部选中，上面全选才能选中做法：给下面所有复选框都绑定点击事件，
      for (var i = 0; i < j_tbs.length; i++) {
        j_tbs[i].onclick = function () {
          //flag控制全选按钮是否选中
          var flag = true;
          //每次点击，都要循环查看下面的所有复选框是否有没选中的，如果有一个没选中的，上面的全选就不变选中
          for (var i = 0; i < j_tbs.length; i++) {
            if (!j_tbs[i].checked) {
              flag = false;
              break; //break可以退出for循环 这样可以提高效率 因为只要有一个没有选中下面就无需判断了
            }
          }
          j_cbAll.checked = flag;
        };
      }
    </script>
  </body>
</html>


## 自定义属性的操作
1.获取属性值
①element.属性  获取属性值  
②element.getAtrribute('属性')；只要获得自定义的属性（标准），程序员自己添加的属性称为自定义属性
2.设置属性值
①element.属性='值'   设置内置属性值
②element.setAtrribute('属性','值');  主要针对于自定义属性
3.移除属性 
element.removeAtrribute('属性');

案例：tab栏切换（重点案例）
当鼠标点击上面相应的选项卡（tab），下面内容跟随变化
案例分析：①Tab栏切换有2个大的模块②上面的选项卡点击某一个，当前这一个底色会是红色，其余不变（排他思想）修改类名的方式③下面的模块内容，会跟随上面的选项卡变化，所以下面模块变化写到点击事件里面④规律：下面的模块显示内容和上面的选项卡一一对应，相匹配
⑤核心思路：给上面的tab_list里面的所有小li添加自定义属性，属性值从0开始编号⑥当我们点击tab_list里面的某个小li，让tab_con里面的对应序号的内容显示，其余隐藏（排他思想）
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .tab_list li {
        float: left;
        height: 39px;
        line-height: 39px;
        padding: 0 20px;
        text-align: center;
        cursor: pointer;
      }
      .tab_list .current {
        background-color: #c81623;
        color: #fff;
      }
      .item_info {
        padding: 20px 0 0 20px;
      }
      .item {
        display: none;
      }
    </style>
  </head>
  <body>
    <div class="tab">
      <div class="tab_list">
        <ul>
          <li class="current">商品介绍</li>
          <li>规格与包装</li>
          <li>售后保障</li>
          <li>商品评价（5000）</li>
          <li>手机社区</li>
        </ul>
      </div>
      <div class="tab_con">
        <div class="item" style="display: block;">
          商品介绍模块内容
        </div>
        <div class="item">
          规格与包装模块内容
        </div>
        <div class="item">
          售后保障模块内容
        </div>
        <div class="item">
          商品评价（5000）模块内容
        </div>
        <div class="item">
          手机社区模块内容
        </div>
      </div>
    </div>
    <script>
      //获取元素
      var tab_list = document.querySelector(".tab_list");
      var lis = tab_list.querySelectorAll("li");
      var items = document.querySelectorAll(".item");
      //for循环绑定点击事件
      for (var i = 0; i < lis.length; i++) {
        //开始给5个小li设置索引号 (自定义属性)
        lis[i].setAttribute("index", i);
        lis[i].onclick = function () {
          ////1.上面的选项卡点击某一个，当前这一个底色会是红色，其余不变（排他思想）修改类名的方式

          //排他思想：干掉所有人，其余的li清除class这个类
          for (var i = 0; i < lis.length; i++) {
            lis[i].className = "";
          }
          //留下我自己
          this.className = "current";
          //2.下面的显示内容模块：下面的模块内容，会跟随上面的选项卡变化
          var index = this.getAttribute("index");
          //干掉所有人，让其余的item 这些div隐藏
          for (var i = 0; i < lis.length; i++) {
            items[i].style.display = "none";
          }
          //留下我自己 让对应的item显示出来
          items[index].style.display = "block";
        };
      }
    </script>
  </body>
</html>


## H5自定义属性
自定义属性目的：是为了保存并使用数据。有些数据可以保存到页面，而不用保存到数据库中
自定义属性获取是通过getAtrribute('属性')获取
但是有些自定义属性很容易引起歧义，不容易判断是元素的内置属性还是自定义属性
H5给我们新增了自定义属性：
1.设置H5自定义属性
H5规定自定义属性data开头作为属性名并且赋值
比如<div data-index='1'></div>或者使用JS设置element.setAtrribute('data-index',2);
2.获取H5自定义属性
①兼容性获取  element.getAtrribute('data-index');
②H5新增element.dataset.index或者element.dataset['index'];
dataset是一个集合 里面存放了所有以date开头的自定义属性   它只能获取date-开头的属性
注：如果自定义属性里面有多个-链接的单词，我们获取的时候采取 驼峰命名法 element.dataset.listName/element.dataset['listName']

# 节点操作
##  为什么学习节点操作
### 获取元素通常使用两种方式：
1.利用SOM提供的方法获取元素
①document.getElementById()
②document.getElementByTagName()
③document.querySelector()等
逻辑性不强，繁琐
2.利用节点层级关系获取元素
①利用父子兄节点关系获取元素
②逻辑性强，但是兼容性稍差

这两种方式可以获取元素节点，我们后面都会使用，但是节点操作更简单

## 节点概述
网页中所有的内容都是节点（标签、属性、文本、注释等），在DOM中，节点使用node来表示
HTML DOM树中的所有节点均可通过JavaScript进行访问，所有HTML元素（节点）均可被就修改，也可以创建或删除

一般地，节点至少拥有nodeType(节点类型)、nodeName(节点名称)和nodeValue(节点值)这三个基本属性

元素节点 nodeType 为1
属性节点 nodeType 为2
文本节点 nodeType 为3（文本节点包含文本、空格、换行等）
在实际开发中 节点操作主要操作的是元素节点