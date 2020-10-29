# Web APIs
①与JavaScript 语法阶段的关联性  
②什么是API：Application Programming Interface 应用程序编程接口 是一些预先定义的函数，目的是提供应用程序与开发人员基于软件或硬件得计访问一组例程的能力，而又无需访问源码，或者理解内部工作机制的细节  简单理解：API是给程序员提供的一种工具，以便能更轻松的实现想要完成的功能 
③什么是Web API：是浏览器提供的一套操作浏览器功能和页面元素的API（BOM和DOM）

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
使用document.getElementsByTagName()方法可以返回带有指定标签名的对象的集合 返回的是获取过来的元素对象的集合 以伪数组的形式（有长度，有索引号）存储的  eg：console.log(lis[0]); 
如果要依次打印所有的元素对象 则要遍历   得到的元素对象是动态的
如果页面中只有一个所找的标签，返回的还是伪数组的形式
如果页面中没有这个元素，返回的空的伪数组形式

element.getElementsByTagName() 可以得到这个元素里面的某些标签
doucument.getElementsByClassName('类名'); 根据类名获取某些元素的集合
③通过HTML5新增的方法获取
doucument.querySelector('选择器');返回指定选择器的第一个元素对象 切记选择器要加符号（#/.）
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

执行事件的步骤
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
1.利用DOM提供的方法获取元素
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

## 节点层级：利用DOM树可以把节点分为不同的层级关系，常见的是父子兄层级关系
### 父子节点
1.父级节点:node.parentNode 得到的是离元素最近的父级节点（亲爸爸）如果找不到父节点就返回为null   eg：
2.子节点：
①parentNode.childNodes(标准) 返回的是包含指定的子节点的集合(包含元素节点，文本节点等等)，该集合为即时更新的集合  eg：ui.childNodes;
②parentNode.children(非标准)   只返回子元素节点，其余节点不反回（重点掌握）
返回第一个和最后一个子节点
③parentNode.firstChild 第一个子节点，不管是文字节点还是元素节点都一起取到
④parentNode.lastChild 最后一个子节点，不管是文字节点还是元素节点都一起取到
⑤parentNode.firstElementChild 有兼容性问题 IE9以上才支持
⑥parentNode.lastElementChild   有兼容性问题 IE9以上才支持

那么怎么解决操作不方便和兼容性问题呢？实际开发使用
1.如果想要第一个子元素节点，可以使用parentNode.children[0]
2.如果想要最后一个子元素节点，可以使用parentNode.children[length-1]

案例：下拉菜单
①导航里面的li都有鼠标经过效果，所以需要循环注册鼠标事件
②核心原理：当鼠标经过li时 里面的下拉菜单ul（是li的第二个孩子）显示，当鼠标离开，则ul隐藏

代码没写好

### 兄弟节点
1.node.nextSibling  nextSibling返回当前元素的下一个兄弟节点，找不到则返回null，也是包含元素节点和文本节点等所有的节点
2.node.previousSibling  previousSibling返回当前元素的上一个兄弟节点，找不到则返回null，也是包含元素节点和文本节点等所有的节点

3.node.nextElementSibling   nextElementSibling返回的是当前元素的下一个兄弟元素节点，找不到则返回null
4.node.previousElementSibling   previousElementSibling返回的是当前元素的上一个兄弟元素节点，找不到则返回null
注意：3&4这两个方法有兼容性问题，IE9以上才支持
如何解决兼容性问题？自己封装一个兼容性的函数
function getNextElementSibling(element){
    var el = element;
    while (el==el.nextSibling){
        if(el.nodeType===1){
            return el;
        }
    }
    return null;
}
我们想要页面添加一个新的元素：1.创建元素2.添加元素
### 创建节点
document.createElement('tagName')  
document.createElement('tagName')  方法创建有tagName指定的HTML元素。因为这些元素原先不存在，是根据我们的需求动态动态生成的，所以我们也称为动态创建元素节点
### 添加节点
1.node.appendChild(child)  其中node是父节点，child是子节点  后面追加元素（类似于数组中的push）
node.appendChild(child)方法将一个节点添加到指定父节点的子节点列表末尾。类似于css里面的after伪元素  
2.node.insertBefore(child,指定元素)
node.insertBefore()方法将一份节点添加到父节点的指定子节点前面，类似于css里面的before伪元素


案例：简单版发布留言案例
①核心思路：点击按钮之后，就动态创建一个li，添加到ul里面
②创建li的同时，把文本域里面的值通过li.innerHTML赋值给li
③如果想要新的留言在后面显示就用appendChild如果想要前面显示就用insetBefore
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style></style>
  </head>
  <body>
    <textarea name="" id="">123</textarea>
    <button>发布</button>
    <ul></ul>
    <script>
      //获取元素
      var btn = document.querySelector("button");
      var text = document.querySelector("textarea");
      var ul = document.querySelector("ul");
      btn.onclick = function () {
        //避免没有输入内容添加一个空的li
        if (text.value == "") {
          alert("您没有输入内容");
          return false;
        } else {
          //用户输入了内容
          //①创建元素
          var li = document.createElement("li");
          //再给li赋值，即用户的评论内容（先创建再赋值）
          li.innerHTML = text.value;
          //②添加元素
          ul.appendChild(li);
        }
      };
    </script>
  </body>
</html>


## 删除节点
node.removeChild(child)
node.removeChild(child)方法从DOM中删除一个子节点，返回删除的节点，node为父节点，child为子节点（要删除的 ）

案例：删除留言
案例分析：
①当我们把文本域里面的值赋值给li的时候，多添加一个删除的链接
②需要把所有的链接获取过来，当我们点击当前的链接的时候，删除当前链接所在的li
③阻止链接跳转需要添加javascript:void(0);或者javascript:;
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      ul {
        margin-top: 50px;
      }
      li {
        width: 300px;
        padding: 5px;
        background-color: rgb(245, 209, 243);
        color: red;
        font-size: 14px;
        margin: 15px 0;
      }
      li a {
        float: right;
      }
    </style>
  </head>
  <body>
    <textarea name="" id=""></textarea>
    <button>发布</button>
    <ul></ul>
    <script>
      //获取元素
      var btn = document.querySelector("button");
      var text = document.querySelector("textarea");
      var ul = document.querySelector("ul");
      btn.onclick = function () {
        //避免没有输入内容添加一个空的li
        if (text.value == "") {
          alert("您没有输入内容");
          return false;
        } else {
          //用户输入了内容
          //①创建元素
          var li = document.createElement("li");
          //再给li赋值，即用户的评论内容（先创建再赋值）
          li.innerHTML = text.value + "<a href='javascript:;'>删除</a>";
          //②添加元素
          //ul.appendChild(li);
          ul.insertBefore(li, ul.children[0]);
          var as = document.querySelectorAll("a");
          for (var i = 0; i < as.length; i++) {
            as[i].onclick = function () {
              ul.removeChild(this.parentNode);
            };
          }
        }
      };
    </script>
  </body>
</html>
## 复制节点
node.cloneNode()
node.cloneNode()方法返回调用该方法的节点的一个副本，也称为克隆节点/拷贝节点，①括号为空或者里面是false的话 是浅拷贝 只复制标签 不复制里面的内容②括号为空或者里面是true的话 是深拷贝 复制标签 并且复制里面的内容

案例：动态生成表格
案例分析：①因为里面的学生数据都是动态的，我们需要js动态生成，这里我们模拟数据，自定义好数据，数据我们采用对象形式存储②所有的数据都是放在tbody里面的行里面③因为行很多，我们需要循环创建多个行（对应多个人）④每个行里面又有很多单元格（对应里面的属性）我们还继续使用循环创建多个单元格，并且把数据存到里面（双重for循环）⑤最后一列单元格时删除，需要单独创建单元格
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      table {
        width: 500px;
        margin: 100px auto;
        border-collapse: collapse;
        text-align: center;
      }
      td,
      th {
        border: 1px solid #333;
      }
      thead tr {
        height: 40px;
        background-color: #ccc;
      }
    </style>
  </head>
  <body>
    <table cellspacing="0">
      <thead>
        <tr>
          <th>姓名</th>
          <th>科目</th>
          <th>成绩</th>
          <th>操作</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
    <script>
      //1.先去准备好学生的数据
      var dates = [
        {
          name: "魏璎珞",
          subject: "JavaScript",
          score: 100,
        },
        {
          name: "弘历",
          subject: "JavaScript",
          score: 100,
        },
        {
          name: "傅恒",
          subject: "JavaScript",
          score: 100,
        },
        {
          name: "明玉",
          subject: "JavaScript",
          score: 100,
        },
      ];
      //2.往tbody里面创建行，有几个人创建几个行（数组的长度）
      var tbody = document.querySelector("tbody");
      for (i = 0; i < dates.length; i++) {
        //外面的for循环管行tr
        //创建tr行 赋值给
        var tr = document.createElement("tr");
        //插入行
        tbody.appendChild(tr);
        //行里面创建单元格td 单元格的数量取决于每个对象里面的属性个数 for循环遍历对象得到
        for (var k in dates[i]) {
          //里面的for循环管列td
          //创建单元格
          var td = document.createElement("td");
          //把对象里面的属性值给td
          td.innerHTML = dates[i][k];
          tr.appendChild(td);
        }
        //创建最后一列的有删除两个字的单元格
        var td = document.createElement("td");
        td.innerHTML = '<a href="javascript:;">删除</a>';
        tr.appendChild(td);
      }
      //删除操作：把所有的a都获取过来，点击删除，把a所在的行删除
      var as = document.querySelectorAll("a");
      for (var i = 0; i < as.length; i++) {
        as[i].onclick = function () {
          //点击a 删除a所在的行 a的爸爸时单元格 a的爷爷才是它所在的行
          tbody.removeChild(this.parentNode.parentNode);
        };
      }
      // 遍历对象:for(var k in obj){
      //     k得到的是属性名
      //     obj[k]得到的是属性值
      // }
    </script>
  </body>
</html>

## 三种动态创建元素的区别
1.document.write() 是直接将内容写入页面的内容流，但是文档流执行完毕，则它会导致页面全部重绘
2.innerHTML 创建多个元素效率更高（不要拼接字符串，采取数组形式拼接），结构稍微复杂
3.document.createElement()创建多个元素效率稍微低一点，但是结构清晰

# 事件高级
## 注册事件概述
给元素添加事件，称为注册事件或者绑定事件
注册事件有两种方式：传统方式和方法监听注册方式
a.传统注册方式：①利用on开头的事件onclick②<button onclick="alert('hi~')"></button>③btn.onclick=function(){}④特点：注册事件的唯一性⑤同一个元素同一个事件只能设置一个处理函数，最后注册的处理函数将会覆盖前面注册的处理函数
b.方法监听注册方式①w3c标准 推荐方式②addEventListener它是一个方法③IE9之前的IE不支持此方法 可使用attachEvent()代替④特点：同一个元素同一个事件可以注册多个监听器（function）⑤按注册顺序依次执行

## addEventListener事件监听方式(IE9之前的IE不支持此方法)
eventTarget.addEventListener(type,listener[,useCapture])
eventTarget.addEventListener()方法将指定的监听器注册到eventTarget（目标对象）上，当该对象触发指定的事件时，就会执行事件处理函数①type：事件类型字符串。比如click、mouseover,注意这里不到带on，要加引号②Listener：事件处理函数，事件发生时，会调用该监听函数③useCapture：可选参数，是一个布尔值，默认是false，学会DOM事件流后，我们再进一步学习 
 eg：btns[1].addEventListener('click',function(){
      alert(33);
})

## attachEvent事件监听方式(IE9之前的IE)
eventTarget.attachEvent(eventNameWithOn,callback)
eventTarget.attachEvent()方法将指定的监听器注册到eventTarget（目标对象）上，当该对象触发指定的事件时，指定的回调函数就会被执行，该方法接受两个参数①eventNameWithOn：事件类型字符串，比如onclick、onmouseover 这里要带on②callback：事件处理函数，当目标触发事件时回调函数被调用

## 删除事件（解绑事件）
1.传统方式删除事件:enentTarget.onclick=null;
2.方法监听注册方式
①eventTarget.removeEventListener(type,listener[,useCapture])
eg:div[1].addEventListener('click',fn)//里面的fn 不需要调用加小括号
function fn(){
   alert(88);
   div[1].removeEventListener('click',fn);
}
②eventTarget.detachEvent(eventNameWithOn,callback)

# DOM事件流
事件流描述的是从页面中接收事件的顺序
事件发生时会在元素节点之间按照特定的顺序传播，这个传播过程即DOM事件流
比如我们给一个div注册了点击事件：
DOM流分为三个阶段：①捕获阶段②当前目标阶段③冒泡阶段
事件冒泡：IE最早提出，事件开始时由最具体的元素接收，然后逐级向上传播到DOM最顶层节点的过程
事件捕获：网景最早提出，由DOM最顶层节点开始，然后逐级向上传播到最具体的元素接收的过程

addEventListener()  如果第三个参数是true 那么则处于捕获阶段
eg：son.addEventListener('click',function(){
    alert('son');
},true);
如果第三个参数是false 那么则处于冒泡阶段


## 事件对象 
eg：div.onclick=function(event){}
div.addEventListener('click',function{e})
1.event就是一个事件对象，写到我们侦听函数的小括号里面 当形参来看
2.事件对象只有有了事件才会存在，它是系统给我们自动创建的，不需要我们传递形参
3.事件对象 是 我们事件的一系列相关数据的集合 跟事件相关的 比如鼠标点击里面就包含了鼠标的相关信息，鼠标坐标啊，如果是键盘事件的话 里面就包含键盘的信息 比如 判断用户按下了哪个键
4.这个事件对象可以自己命名，比如 event、evt、e
5.事件对象也有兼容性问题 ie678 通过window.event来获取事件对象  
兼容性写法 e=e||window.event 

事件对象常见的属性和方法
1.e.target 返回触发事件的对象  与this不同 this是绑定事件的对象 
ie678不兼容 用e.srcElement
2.e.type 返回mouseover、mouseout、click(不带on)
3.阻止默认行为（事件）让链接不跳转/让提交按钮不提交
e.preventDefault()   低版本浏览器：e.returnValue
return false;高低版本都支持，没有兼容性问题  但是后面的代码将不执行&只限于传统的注册方式
4.阻止事件冒泡 怎么阻止冒泡
事件冒泡：开始是由最具体的数据接收，然后逐级向上传播到DOM最顶层节点
事件冒泡本身的特征  会带来的坏处，也会带来的好处，需要我们灵活掌握

阻止事件冒泡
标准写法：利用事件对象里面的stopPropagation()方法
兼容问题：后面跟一个e.cancelBubble=true;

if(e&&e.stopPropagation){
    e.stopPropagation();
}else{
    window.event.cancelBubble=true;
}

事件委托（代理、委派）
生活中的场景：100个同学  100个快递
事件委托也称为事件代理，在jQuery里面称为事件委派 
**事件委托的原理：不是每个子节点单独设置事件监听器，而是事件监听器设置在其父节点上，然后利用冒泡原理影响设置每个子节点**

案例：ul里面包含还几个小li  给ul注册点击事件，然后利用事件对象的target来找到当前点击的li，因为点击li，事件会冒泡到ul上，ul有注册事件，就会触发事件监听器

事件委托的作用：我们只操作了一次DOM，提高了程序的性能
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <ul>
      <li>知否知否，点我应有弹框在手！</li>
      <li>知否知否，点我应有弹框在手！</li>
      <li>知否知否，点我应有弹框在手！</li>
      <li>知否知否，点我应有弹框在手！</li>
      <li>知否知否，点我应有弹框在手！</li>
    </ul>
    <script>
      //事件委托的核心原理：给父节点添加侦听器，利用事件冒泡影响每个子节点
      var ul = document.querySelector("ul");
      ul.addEventListener("click", function (e) {
        alert("知否知否，点我应有弹框在手！");
        //e.target 可以得到我们点击的对象
        e.target.style.backgroundColor = "pink";
      });
    </script>
  </body>
</html>

常用的鼠标事件
1.禁止鼠标右键菜单
contextmenu主要控制应该何时显示上下文菜单，主要用于程序员取消默认的上下文菜单
document.addEventListener('contextmenu',function(e){
    e.preventDefault();
})
2.禁止鼠标选中（selectstart开始选中）
document.addEventListener('selectstart',function(e){
    e.preventDefault();
}) 

鼠标事件对象 event对象代表事件的状态，跟事件相关的一系列信息的集合，现阶段主要用鼠标事件对象 MouseEvent和键盘事件对象 KeyboardEvent

e.clientX  返回鼠标相对于浏览器窗口可视化的X坐标
e.clientY  返回鼠标相对于浏览器窗口可视化的Y坐标
e.pageX   返回鼠标相对于文档页面的X坐标 IE9+支持
e.pageY   返回鼠标相对于文档页面的Y坐标 IE9+支持
e.screenX  返回鼠标相对于电脑屏幕的X坐标
e.screenY  返回鼠标相对于电脑屏幕的Y坐标 

案例：跟随鼠标的天使
案例分析：①鼠标不断的移动，使用鼠标移动事件：mousemove②在页面中移动，给document注册时间③图片要移动距离，而且不占位置，我们使用绝对定位即可④核心原理：每次鼠标移动，我们都会获得最新的鼠标坐标，把这个x和y坐标作为图片的top和left值就可以移动图片
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      img {
        position: absolute;
      }
    </style>
  </head>
  <body>
    <img src="images/openeyes.png" alt="" />
    <script>
      var pic = document.querySelector("img");
      document.addEventListener("mousemove", function (e) {
        //mousemove只要我们鼠标移动1px，就会触发这个事件
        //核心原理：每次鼠标移动，我们都会获得最新的鼠标坐标，把这个x和y坐标作为图片的top和left值就可以移动图片
        var x = e.pageX;
        var y = e.pageY;
        //千万不要忘记给元素top，left加单位
        pic.style.left = x + "px";
        pic.style.top = y + "px";
      });
    </script>
  </body>
</html>


## 常用的键盘事件
①onkeyup:某个键盘按键被松开时触发
docuemnt.onkeyup=function(){};
document.addEventListener('keyup',function(){});
②onkeydown:某个键盘按键被按下时触发
③onkeypress:某个键盘按键被按下时触发 但是它不识别功能键 比如 crtl shift 箭头等
三个事件的执行顺序：onkeydown>onkeypress>onkeyup

## 键盘事件对象
keyCode:返回的是被按下的键的ASCII码值，来判断按下的是哪个键
我们的keyup和keydown不区分大小写，a和A得到的都是65
keypress事件区分大小写

案例：模拟京东按键输入内容，当我们按下s键，光标就定位到搜索框
案例分析：①核心思路：检测用户是否按下了s键，如果按下s键，就把光标定位到搜索框里面②使用键盘事件对象里面的keyCode判断用户按下的是否是s键③搜索框获得焦点：使用js里面的focus()方法
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <input type="text" />
    <script>
      var search = document.querySelector("input");
      document.addEventListener("keyup", function (e) {
        if (e.keyCode === 83) {
          search.focus();
        }
      });
    </script>
  </body>
</html>

案例：模拟京东快递单号查询
要求：当我们在文本框中输入内容时，文本框上面自动显示大字号的内容
案例分析：
①快递单号输入内容时，上面的大号字(con)显示  （它里面的字号更大）
②表单检测用户输入：给表单添加键盘事件
③同时把快递单号里面的值（value）获取过来通过innerText赋值给con盒子作为内容
④如果快递单号里面内容为空，则隐藏大号字体盒子con
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .search {
        position: relative;
        width: 178px;
        margin: 100px;
      }
      .con {
        display: none;
        position: absolute;
        top: -40px;
        width: 171px;
        border: 1px solid rgba(0, 0, 0, 0.2);
        box-shadow: 0 2px 4px rgba(0, 0);
        padding: 5px 0;
        font-size: 18px;
        line-height: 20px;
        color: #333;
      }
      .con::before {
        content: "";
        width: 0;
        height: 0;
        position: absolute;
        top: 28px;
        left: 18px;
        border: 8px solid #000;
        border-style: solid dashed dashed;
        border-color: #fff transparent transparent;
      }
    </style>
  </head>
  <body>
    <div class="search">
      <div class="con">123</div>
      <input type="text" placeholder="请输入您的快递单号" class="jd" />
    </div>

    <script>
      // ①快递单号输入内容时，上面的大号字(con)显示  （它里面的字号更大）
      // ②表单检测用户输入：给表单添加键盘事件
      // ③同时把快递单号里面的值（value）获取过来通过innerText赋值给con盒子作为内容
      // ④如果快递单号里面内容为空，则隐藏大号字体盒子con
      var con = document.querySelector(".con");
      var jd_input = document.querySelector(".jd");
      jd_input.addEventListener("keyup", function () {
        if (this.value != "") {
          con.style.display = "block";
          con.innerText = this.value;
        } else {
          con.style.display = "none";
        }
      });

    </script>
  </body>
</html>
注：为什么用keyup 不用keydown或者keypress?  这两个是事件触发的时候 内容还没有存入input里面 所以第一个为空  就不显示con  keypress更不行 不识别功能键（删除 ）
补充：当文本框失去焦点 con隐藏  当文本框获得焦点时候 con又显示
//失去焦点时候 隐藏con
      jd_input.addEventListener("blur", function () {
        con.style.display = "none";
      });
      //获得焦点时候 显示con
      jd_input.addEventListener("focus", function () {
        //里面的值不为空才显示con 如果是空也显示的话 con里面的初始值就显示出来了
        if (this.value != "") {
          con.style.display = "block";
        }
      });

# BOM
## 什么是BOM:BOM（Brower Object Model）即浏览器对象模型，它提供了独立于内容而与浏览器窗口进行交互的对象，其核心对象是window
BOM由一系列的对象构成，并且每个对象都提供了很多方法与属性
BOM缺乏标准，JavaScript语法的标准化组织是ECMA，DOM的标准化阻止是 W3C ，BOM 最初是Netscape浏览器标准的一部分（兼容性比较差）
## DOM 与BOM的对比
DOM
①文档对象模型
②DOM就是把【文档】当作一个【对象】来看待
③DOM的顶级对象是document
④DOM主要学习的是操作页面元素
⑤DOM是W3C标准规范
BOM
①浏览器对象模型
②把【浏览器】当做一个【对象】来看待
③BOM的顶级对象是window
④BOM学习的是浏览器窗口交互的一些对象
⑤BOM是浏览器厂商在各自浏览器上定义的，兼容性较差

## BOM的构成
BOM比DOM更大，它包含了DOM
window：document、location、navigation、screen、history
window对象是浏览器的顶级对象，它具有双重角色：
①它是JS访问浏览器窗口的一个接口（改变浏览器窗口的大小/让浏览器滚动、刷新页面）
②它是一个全局对象，定义在全局作用域中的变量，函数都会变成window对象的属性和方法；在调用的时候可以省略window，前面学习的对话框都属于window的对象方法，如alert()、prompt()等
注：window下面的一个特殊属性window.name(不要var name=10;)

## window对象常见的事件
### 窗口加载事件：window.onload
window.onload=function(){}或者window.addEventListener('load',function(){})
当文档内容完全加载完成会触发该事件（包括图像，脚本文件，CSS文件等），就调用的处理函数
注意：
①有了window.onload就可以把JS代码写在页面的上方，因为onload是等页面内容全部加载完毕再去执行处理函数
②window.onload传统注册事件方式只能写一次，如果有多个，会以最后一个window.onload为准
③如果使用addEventListener则没有限制

类似的document.addEventListener('DOMContentLoaded',function(){})
DOMContentLoaded事件触发时，仅当DOM加载完成，不包括样式表、图片、flash等等，就开始执行交互，IE9以上才支持；如果页面的图片很多的话，从用户访问到onload触发可能需要较长的时间，交互效果据不能实现，必然影响用户体验，此时DOMContentLoaded事件比较合适

①load是等页面内容全部加载完毕，包含页面dom元素、图片、flash、css等等，才开始执行
②DOMContentLoaded是DOM加载完毕（不包括样式表、图片、flash等等）就执行，加载速度比load快


## 调整窗口大小事件 媒体查询 
window.onresize=function(){}
window.addEventListener("resize",function(){});
注意：①只要窗口大小发生像素变化，就会触发这个事件②我们经常利用这个事件完成响应式布局。window.innerWidth当前屏幕的宽度

## 两种定时器
window对象给我们提供了2个非常好用的方法-定时器
setTimeout()
setInterval()
### window.setTimeout(调用函数，[延迟的毫秒数])   
setTimeout()方法用于设置一个定时器，该定时器在定时器到期后执行调用函数
1.这个window在调用的时候可以省略
2.这个延迟时间单位是毫秒。eg：2000 就是2秒  （可以省略，如果省略默认的是0）
3.这个调用函数可以直接写函数 还可以写 函数名  （还有一个不提倡写法'函数名（）'）
4.页面中可能有很多的定时器，预防混淆，我们经常给定时器加标识符
setTimeout(function(){
    console.log('时间到了');
},2000);

这个调用函数我们也称为回调函数callback
普通函数是按照代码顺序直接调用
而这个函数，需要等待时间，时间到了才去调用这个函数，因此称为回调函数简单理解：回调，就是回头调用的意思。上一件事干完，再回头调用这个函数（以前我们讲的element.onclick=function(){}或者element.addEventListener("click",fn)里面的函数也是回调函数）


案例：5秒钟自动关闭的广告
案例分析：①核心思路：5秒钟之后，就把这个广告隐藏起来②用定时器setTimeout
<img src='' alt='' class='ad'>
<script> 
     var ad=document.querySelector('.ad');
     setTimeout(function(){
       ad.style.diaplay='none';
},5000);
</script>



## 停止setTimeout()定时器
window.clearTimeout(timeout ID)  
window可以省略
eg：
var timer=setTimeout(function(){
       ad.style.diaplay='none';
},5000);
ID就是timer
ad.addEventListener('click',function(){
   clearTimeout(timer);
})


### setInterval()定时器
window.setInterval(回调函数，[间隔的毫秒数]);
setInterval()方法重复调用一个函数，每隔一个时间，就去调用一次回调函数
1.这个window在调用的时候可以省略
2.这个延迟时间单位是毫秒。eg：2000 就是2秒  （可以省略，如果省略默认的是0）
3.这个调用函数可以直接写函数 还可以写 函数名  （还有一个不提倡写法'函数名（）'）
4.页面中可能有很多的定时器，预防混淆，我们经常给定时器加标识符

案例：京东秒杀倒计时
案例分析：
①这个倒计时是不断变化的，因此需要定时器来自动变化（setInterval）
②三个黑色盒子里面分别存放时分秒
③三个黑色盒子利用innerHTML放入计算的小时、分钟、秒数
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style></style>
  </head>
  <body>
    <div>
      <span class="hour">1</span>
      <span class="minute">2</span>
      <span class="second">3</span>
    </div>
    <script>
      var hour = document.querySelector(".hour");
      var minute = document.querySelector(".minute");
      var second = document.querySelector(".second");
      var inputTime = +new Date("2020-9-3 18:00:00");
      countDown();
      setInterval(countDown, 1000);
      function countDown() {
        var nowTime = +new Date();
        var times = (inputTime - nowTime) / 1000;
        var h = parseInt((times / 60 / 60) % 24);
        h = h < 10 ? "0" + h : h;
        hour.innerHTML = h;
        var m = parseInt((times / 60 / 60) % 60);
        m = m < 10 ? "0" + m : m;
        minute.innerHTML = m;
        var s = parseInt(times % 60);
        s = s < 10 ? "0" + s : s;
        second.innerHTML = s;
      }
    </script>
  </body>
</html>

## 停止setInterval()定时器
window.clearInterval(IntervalID);

案例：发送短信功能，点击按钮后，该按钮60秒之内不能在此点击，防止重复发送短信
案例分析：
①按钮点击之后，会禁用 disable为true
②同时按钮里面的内容会变化，注意button里面的内容通过innerHtml修改
③里面的秒数是有变化的，因此需要用到定时器
④定义一个变量，在定时器里面，不断递减
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    手机号码：<input type="number" /><button>发送</button>
    <script>
      var btn = document.querySelector("button");
      var time = 3;
      btn.addEventListener("click", function () {
        this.disabled = true;
        var timer = setInterval(function () {
          if (time == 0) {
            clearInterval(timer);
            btn.disabled = false;
            btn.innerHTML = "发送";
            time = 3;
          } else {
            btn.innerHTML = "还剩下 " + time + " 秒";
            time--;
          }
        }, 1000);
      });
    </script>
  </body>
</html>


## this的指向问题
this的指向在函数定义的时候是确定不了的，只有函数执行的时候才能确定this到底指向谁，一般情况下this的最终指向的是那个调用它的对象
1.在全局作用域或者普通函数中的this指向全局对象window(注意定时器里的this指向window)
2.方法调用中谁调用 this指向谁
3.构造函数中this指向构造函数的实例

## JS执行队列
Javascript语言的一大特点就似乎单线程，也就是说，同一时间只能做一件事情。这是因为JavaScript这门脚本语言诞生的使命所致——JavaScript是为处理页面中用户的交互，以及操作DOM而诞生的。比如我们对某个DOM元素进行添加和删除操作，不能同时进行。应该先进行添加，之后再删除。

单线程就意味着，所有任务需要排队，前一个任务结束，才会执行后一个任务。这样所导致的问题是：如果JS执行的时间长，这样就会造成页面的渲染不连贯，导致页面渲染加载阻塞的感觉。
## 同步和异步
为了解决这个问题，利用多核CPU的计算能力，HTML提出WebWorker标准，允许JavaScript脚本创建多个线程。于是，JS中出现了同步和异步。
同步：前一个任务结束后再执行后一个任务，程序的执行顺序与人物的排列顺序是一致的，同步的。比如做饭的同步做法：我们要烧水煮饭，等水开了（10分钟之后），再去切菜，炒菜。
异步：你在做一件事情的时候，因为这件事情会花费很长时间，在做这件事情的同时，你可以去处理其他事情。比如做饭的异步做法，我们在烧水的同时，会利用这10分钟，去切菜，炒菜。
它们的本质区别：这条流水线上各个流程的执行顺序不同。

同步任务：同步任务都在主线程上执行，形成一个执行线。
异步任务：Js的异步是通过回调函数实现的
一般而言，异步任务有以下三种类型
1.普通事件，如click、resize等
2.资源加载，如load、error等
3.定时器，包括setinterval、setTimeout

1.先执行执行线中的同步任务
2.异步任务（回调函数）放入任务队列中
3.一旦执行栈中的所有同步任务执行完毕，系统就会按次序读取任务队列中的异步任务，于是被读取的异步任务结束等待状态，进入执行线，开始执行。

事件循环：由于主线程不断的重复获得任务、执行任务、再获取任务、再执行，所以这种机制被称为事件循环（event loop）


## 什么是location对象
window对象给我们提供了一个location属性用于获取或设置窗体的URL，并且可以用于解析URL。因为这个属性返回的是一个对象。所以我们将这个属性也称为location对象

## URL
统一资源定位符（Uniform Resource Locator,URL）是互联网上标准资源的地址。互联网上的每个文件都有一个唯一的URL，它包含的信息指出文件的位置以及浏览器应该怎么处理它

URL的一般语法格式为：protocol://host[:port]/path/[?query]#fragment
protocol:通信协议 常用http,ftp,maito等
host主机（域名）www.itheima.com
port端口号 可选，省略时候用方案的默认端口 如http的默认端口为80
path路径 由 零或多个‘/’符号隔开的字符串，一般用来表示逐级上的一个目录或者文件地址
query参数 以键值对的形式，通过&符号分隔开来
fragment片段 #后面内容 常见于链接 锚点

## location对象的属性
location.href:获取或者设置 整个URL
Location.host 返回主机（域名）
Location.port 返回端口号 如果未写返回 空字符串
Location.pathname 返回路径
Location.searth 返回参数
Location.hash 返回片段 #后面内容 常见于链接锚点


案例：5秒之后自动跳转页面
案例分析:
①利用定时器做倒计时效果
②时间到了，就跳转页面，使用location.href
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <div></div>
    <script>
      var div = document.querySelector("div");
      var timer = 5;
      setInterval(function () {
        if (timer == 0) {
          location.href = "http://www.cabp.com.cn";
        } else {
          div.innerHTML = "您将在" + timer + "秒中之后跳转到首页";
          timer--;
        }
      }, 1000);
    </script>
  </body>
</html>

案例：获取url的参数数据
案例分析：
1.第一个登陆页面，里面的提交表单，action提交到index.html页面
2.第二个页面，可以使用第一个页面的参数，这样实现了一个数据不同页面之间的传递效果
3.第二个页面之所以可以使用第一个页面里面的数据，是利用了URL里面的location.search参数
4.在第二个页面中，需要把这个参数提取
5.第一步去掉? 利用substr
6.第二步 利用=号分割 键 和 值  split('=')
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <div></div>
    <script>
      console.log(location.search);
      //第一步去掉? 利用substr
      var params = location.search.substr(1);
      console.log(params);
      //第二步 利用=号分割 键 和 值  split('=') 将字符串分割成数组
      var arr = params.split("=");
      console.log(arr);
      var div = document.querySelector("div");
      //把数据写入div中
      div.innerHTML = arr[1] + "欢迎您";
    </script>
  </body>
</html>


<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <div></div>
    <script>
      console.log(location.search);
      //第一步去掉? 利用substr
      var params = location.search.substr(1);
      console.log(params);
      //第二步 利用=号分割 键 和 值  split('=') 将字符串分割成数组
      var arr = params.split("=");
      console.log(arr);
      var div = document.querySelector("div");
      //把数据写入div中
      div.innerHTML = arr[1] + "欢迎您";
    </script>
  </body>
</html>


## location对象的方法
location.assign() 跟href一样，可以跳转页面（也称为重定向页面）  记录浏览历史 可以后退
location.replace() 替换页面内容，因为不记录历史，所以不能后退页面
location.reload()  重新加载页面，相当于刷新按钮或者f5  如果参数为true强制刷新 ctrl+f5

## navigator对象
navigator对象包含有关浏览器的信息，他有很多属性，我们最常用的是userAgent,该属性可以返回由客户机发送服务器的user-agent头部的值
下面前端代码可以判断用户哪个终端打开页面，
![](https://s1.ax1x.com/2020/09/12/wUOR0S.png)
if(){
    window.location.href='';
}else{
    window.location.href='';
}

## history对象
window对象给我们提供了一个history对象，与浏览器历史记录进行交互，该对象包含用户（在浏览器窗口中）访问过的URL
history对象的方法：
①back() 后退
②forward() 前进
③go() 前进后退功能  参数如果是1 前进1个页面 如果是-1 后退1个页面

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <a href="list.html">惦记我去往列表页</a>
    <button>前进</button>
    <script>
      var btn = document.querySelector("button");
      btn.addEventListener("click", function () {
        //history.forward();
        history.go(1);
      });
    </script>
  </body>
</html>



<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <a href="index.html">点击我去往首页</a>
    <button>后退</button>
    <script>
      var btn = document.querySelector("button");
      btn.addEventListener("click", function () {
        //history.back();
        history.go(-1);
      });
    </script>
  </body>
</html>



# PC端网页特效
## 元素偏移量offset系列
### offset概述
offset翻译过来就是偏移量，我们使用offset系列相关属性可以动态的得到该元素的位移（偏移），大小等。
①获得元素距离带有定位的父元素的位置
②获得元素自身的大小
③注意：返回的数值都不带单位

offset系列常用的属性
element.offsetParent 返回作为该元素带有定位的父级元素 如果父级都没有定位则返回body
element.offsetTop 返回元素相对带有定位父元素上方的偏移
element.offserLeft 返回元素相对带有定位父元素左边框的偏移
element.offsetWidth 返回自身包括padding、边框、内容区的宽度，返回值不带单位
element.offsetHeight 返回自身包括padding、边框、内容区的高度，返回数值不带单位

### offset与style的区别
offset
offset可以得到任意样式表（行内、内嵌）中的样式值
offset系列获得的数值是没有单位的
offsetWidth包含padding+border+width
offsetWidth等属性是只读属性，只能获取不能赋值
所以，我们想要获取元素大小位置，用offset更合适

style
style只能得到行内样式表中的样式值
style.width获得的是带有单位的字符串
style.width获得不包含padding和border的值
style.width是可读写属性，可以获取也可以赋值
所以，我们想要给元素更改值，则需要用style改变

案例：获取鼠标在盒子内的坐标
①首先得到鼠标在页面中的坐标（e.pageX,e.pageY）
②其次得到盒子在页面中的距离（box.offsetLeft,box.offsetTop）
③用①减去②得到鼠标在盒子内的距离
④如果想要移动一下鼠标就获得最新的坐标，使用鼠标移动事件mousemove
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .box {
        margin-top: 200px;
        margin-left: 200px;
        width: 200px;
        height: 200px;
        background-color: pink;
      }
    </style>
  </head>
  <body>
    <div class="box"></div>
    <script>
      var box = document.querySelector(".box");

      box.addEventListener("click", function (e) {
        console.log(e.pageX);
        console.log(e.pageY);
        console.log(box.offsetLeft);
        console.log(box.offsetTop);
        var x = e.pageX - box.offsetLeft;
        var y = e.pageY - box.offsetTop;
        this.innerHTML = "x坐标是" + x + "y坐标是" + y;
      });
    </script>
  </body>
</html>

案例：模态框拖拽
弹出框，我们也称为模态框
1.点击弹出层，会弹出模态框，并且显示灰色半透明的遮罩层
2.点击关闭按钮，可以关闭模态框，并且同时关闭灰色半透明遮罩层
3.鼠标放到模块框最上面一行，可以按住鼠标拖拽模态框在页面中移动
4.鼠标松开，可以可以停止拖动模态框移动
案例分析：
1.点击弹出层，模态框和遮挡层就会显示出来display:block;
2.点击关闭按钮，模态框和遮挡层就会隐藏起来display:none;
3.鼠标放到模态框最上面一行，可以按住鼠标拖拽模态框在页面移动
4.鼠标松开，可以停止拖拽模态框移动
5.在页面中拖拽的原理：鼠标按下并且移动，之后松开鼠标 mousedown mousemove mouseup
6.拖拽过程：鼠标移动过程中，获得最新的值赋值给模态框的top和left值，这样模态框可以跟着鼠标走
7.鼠标按下触发的事件源是最上面一行，就是id为title
8.鼠标的坐标 减去 鼠标在盒子内的坐标，才是模态框真正的位置
9.鼠标按下，我们要得到鼠标在盒子内的坐标
10.鼠标移动，就让模态框的坐标设置为：鼠标的坐标 减去 鼠标在盒子内的坐标即可，注意移动事件写到按下事件里面
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .login {
        display: none;
        width: 512px;
        height: 280px;
        position: fixed;
        border: #ebebeb solid 1px;
        left: 50%;
        top: 50%;
        background: #ffffff;
        box-shadow: 0px 0px 20px #ddd;
        z-index: 9999;
        transform: translate(-50%, -50%);
      }
      .login-title {
        width: 100%;
        margin: 10px 0px 0px 0px;
        text-align: center;
        line-height: 40px;
        height: 40px;
        font-size: 18px;
        position: relative;
        cursor: move;
      }
      .login-input-content {
        margin-top: 20px;
      }
      .login-buttton {
        width: 50%;
        margin: 30px auto 0px auto;
        line-height: 40px;
        font-size: 14px;
        border: #ebebeb 1px solid;
        text-align: center;
      }
      .login-bg {
        display: none;
        width: 100%;
        height: 100%;
        position: fixed;
        top: 0px;
        left: 0px;
        background: rgba(0, 0, 0, 0.3);
      }
      a {
        text-decoration: none;
        color: #000000;
      }
      .login-button a {
        display: block;
      }
      .login-input input.list-input {
        float: left;
        line-height: 35px;
        height: 35px;
        width: 350px;
        border: #ebebeb 1px solid;
        text-indent: 5px;
      }
      .login-input {
        overflow: hidden;
        margin: 0px 0px 20px 0px;
      }
      .login-input label {
        float: left;
        width: 90px;
        padding-right: 10px;
        text-align: right;
        line-height: 35px;
        height: 35px;
        font-size: 14px;
      }
      .login-title span {
        position: absolute;
        font-size: 12px;
        right: -20px;
        top: -30px;
        background: #ffffff;
        border: #ebebeb solid 1px;
        width: 40px;
        height: 40px;
        border-radius: 20px;
      }
    </style>
  </head>
  <body>
    <div class="login-header">
      <a id="link" href="javascript:;">点击，弹出登录框</a>
    </div>
    <div class="login" id="login">
      <div id="title" class="login-title">
        登录会员
        <span
          ><a href="javascript:void(0);" id="closeBtn" class="close-login"
            >关闭</a
          ></span
        >
      </div>
      <div class="login-input-content">
        <div class="login-input">
          <label>用户名：</label>
          <input
            type="text"
            placeholder="请输入用户名"
            name="info[username]"
            id="username"
            class=""
          />
        </div>
        <div class="login-input">
          <label>登录密码：</label>
          <input
            type="password"
            placeholder="请输入登陆密码"
            name="info[password]"
            id="login-button-submit"
          />
        </div>
      </div>
      <div class="login-button" id="loginBtn">
        <a href="javascript:void(0);" id="login-button-submit"></a>
      </div>
    </div>
    <!-- 遮盖层 -->
    <div id="bg" class="login-bg"></div>
    <script>
      //1.获取元素
      var login = document.querySelector(".login");
      var mask = document.querySelector(".login-bg");
      var link = document.querySelector("#link");
      var closeBtn = document.querySelector("#closeBtn");
      var title = document.querySelector("#title");
      //2.点击链接link 让mask 和login显示出来
      link.addEventListener("click", function () {
        mask.style.display = "block";
        login.style.display = "block";
      });
      //3.点击closeBtn 就隐藏mask 和login
      closeBtn.addEventListener("click", function () {
        mask.style.display = "none";
        login.style.display = "none";
      });
      //4.开始拖拽
      //①当鼠标按下，就获得鼠标在盒子内的坐标
      title.addEventListener("mousedown", function (e) {
        var x = e.pageX - login.offsetLeft;
        var y = e.pageY - login.offsetTop;
        //②鼠标移动的时候，把鼠标在页面中的做白哦，减去 鼠标在盒子内的坐标就是模态框的left和top值
        document.addEventListener("mousemove", move);
        function move(e) {
          login.style.left = e.pageX - x + "px";
          login.style.top = e.pageY - y + "px";
        }
        //③鼠标弹起，就让鼠标移动时间移除
        document.addEventListener("mouseup", function () {
          document.removeEventListener("mousemove", move);
        });
      });
    </script>
  </body>
</html>


案例：仿照京东的放大镜效果
案例分析：
①整个案例可以分为3个功能模块
②鼠标经过小图片盒子，黄色的遮挡层和大图片盒子显示，离开隐藏2个盒子功能
就是显示和隐藏
③黄色的遮挡层跟随鼠标功能
把鼠标坐标给遮挡层不合适，因为遮挡层坐标以父盒子为准
首先是获得鼠标在盒子的坐标
之后把数值给遮挡层作为left和top值
此时用到鼠标移动事件，但是还是在小图片盒子内移动
发现，遮挡层位置不对，需要再减去盒子自身的高度和宽度得一半
遮挡层不能超出小图片盒子范围
如果小于零，就把坐标设置为0
如果大于遮挡层最大得移动距离，就把坐标设置为最大得移动距离
遮挡层得最大移动距离：小图片盒子宽度 减去遮挡层盒子得宽度
④移动黄色遮挡层，大图片跟随移动功能
求大图片的移动距离公式=遮挡层移动距离*大图片最大移动距离/遮挡层最大移动距离

JS里面要加上下面的一段，意思是页面加载完再执行js语句
window.addEventListener('load',function(){
   var preview_img=document.querySelector('.preview_img'),
   var mask=document.querySelector('.mask');
   var big=document.querySelector('.big');
  //1.当鼠标经过preview_img的时候，mask（遮挡层）和big（大盒子）显示
   preview_img.addEventListener('mouseover',function(){
      mask.style.display='block';
      big.style.display='block';
})
   preview_img.addEventListener('mouseout',function(){
      mask.style.display='none';
      big.style.display='none';
})
//2.鼠标移动的时候让黄色的盒子跟随
   preview_img.addEventListener('mousemove',function(e){
      //（1）先计算出鼠标在盒子内的坐标=鼠标在页面中的坐标-盒子距离浏览器边缘的距离
      var x=e.pageX-this.offsetLeft;
      var y=e.pageY-this.offsetTop;
      //（2）得减去盒子高度和宽度的一半，这样鼠标就在盒子得正中间
      //（3）我们mask移动的距离
      var maskX=x-mask.offsetWidth/2;
      var maskY=y-mask.offsetHeight/2;
      //（4）如果x得坐标小于0，就让它停在0为位置
      if(maskX<=0){
          maskX=0;
}else if(maskX>=preview_img.offsetWidth-mask.offsetWidth){
      maskX=preview_img.offsetWidth-mask.offsetWidth;
}
      if(maskY<=0){
          maskY=0;
}else if(masky>=preview_img.offsetHeight-mask.offsetHeight){
      masky=preview_img.offsetHeight-mask.offsetHeight;
}
      mask.style.left=maskX+'px';
      mask.style.top=maskY+'px';
      //大图片的移动距离公式=遮挡层移动距离maskX*大图片最大移动距离/遮挡层最大移动距离
      //遮挡层得最大移动距离
      var maskMax=preview_img.offsetWidth-mask.offsetWidth;
      //大图片最大移动距离
      var bigImg=document.querySelector('.bigImg');
      var bigMax=bigImg.offsetWidth-big.offsetWidth;
      //大图片最大移动距离X
      var bigX=maskX*bigMax/maskMax;
      //大图片最大移动距离Y
      var bigY=maskY*bigMax/maskMax;
      bigImg.style.left=-bigX+'px';
      bigImg.style.top=-bigY+'px';
})

})

## 元素可视区client系列
client翻译过来是客户端，可以动态的获得边框的大小，元素得大小
element.clientTop 返回元素上边框的大小
element.clientLeft 返回元素左边框的大小
element.clientWidth 返回自身包括padding,内容区的宽度，不含边框，返回数值不带单位
element.clientHeight 返回自身包括padding,内容区的高度，不含边框，返回数值不带单位

案例：淘宝flexible.js源码分析
立即执行函数(function(){})()   不需要调用，立即就能执行的函数
主要作用：创建一个独立的作用域
写法：
①(function(){})()
例如：(function(a,b){
   console.log(a+b);
})(1,2);
②(function(){}());
例如：
(function(a+b){
   console.log(a+b);
}(1，2));
立即执行函数最大的作用就是独立创建了一个作用域，里面的所有变量都是局部变量 不会有命名冲突的情况

## 元素scroll系列属性
scroll翻译过来是滚动，可以动态的获得元素得大小，滚动距离
element.scrollTop 返回被卷去的上侧距离，返回数值不带单位
element.scrollLeft 返回被卷去的左侧距离，返回数值不带单位
element.scrollWidth 返回自身的实际宽度，不含边框，返回数值不带单位
element.scrollHeight 返回自身的实际高度，不含边框，返回数值不带单位
案例：仿淘宝固定右侧侧边栏
①原先侧边栏是绝对定位
②当页面滚动到一定位置，侧边栏改为固定定位
③页面继续滚动，会让返回顶部显示出来 
案例分析：
①需要用到页面滚动事件scroll 因为是页面滚动，所以事件源是document
②滚动到某个位置，就是判断页面被卷去的上部值
③页面被卷去的头部：可以通过window.pageYOffset 获得 如果是被卷去的左侧 window.pageXOffset
④ 注意，元素被卷去的头部是element.scrollTop，如果是页面被卷去的头部则是window.pageYOffset

## mouseseenter和mouseover的区别
mouseseenter只有经过自身才触发
mouseover经过自身和孩子都会触发事件
之所以这样是因为mouseseenter不会冒泡

## 动画函数封装
动画实现原理：
核心原理：通过定时器obj.timer=setlnterval(function(){},30);不断移动盒子位置
实现步骤：
①获取盒子当前位置obj.offsetleft
②让盒子在当前位置加上1个移动距离
obj.style.left=obj.offsetleft+1+'px';
③利用定时器不断重复这个操作（①②）
④加一个结束定时器的条件
clearInterval(timer);
⑤注意此元素需要添加定位，才能使用element.style.left

动画函数的封装
注意：函数要传递2个参数，动画对象和移动到的距离
animate(obj,target){}
eg:
function animate(obj, target) {
           var timer = setInterval(function () {
             if (obj.offsetLeft >= target) {
               //停止动画 本质是停止定时器
               clearInterval(timer);
             }
             obj.style.left = obj.offsetLeft + 5 + "px";
           }, 30);
         }

         var div = document.querySelector("div");
         var span = document.querySelector("span");
         //调用函数
         animate(div, 400);
         animate(span, 600);


动画函数给不同元素记录不同定时器
如果多个元素使用这个动画函数，每次都要var声明定时器，我们可以给不同元素使用不同的定时器（自己专门用自己的定时器）
核心原理：利用JS是一门动态语言，可以很方便的给当前对象添加属性
eg:
 //obj.timer 是给不同的元素指定了不同的定时器
      function animate(obj, target) {
        //bug:当不断地点击按钮，这个元素的速度会越来越快，因为开启了太多的定时器
        //解决方案：让元素只有一个定时器执行,每次先清除之前的定时器
        clearInterval(obj.timer);
        obj.timer = setInterval(function () {
          if (obj.offsetLeft >= target) {
            //停止动画 本质是停止定时器
            clearInterval(timer);
          }
          obj.style.left = obj.offsetLeft + 5 + "px";
        }, 30);
      }

      var div = document.querySelector("div");
      var span = document.querySelector("span");
      var btn = document.querySelector("button");
      //调用函数

      animate(div, 400);
      btn.addEventListener("click", function () {
        animate(span, 600);
      });

 //bug:当不断地点击按钮，这个元素的速度会越来越快，因为开启了太多的定时器
 //解决方案：让元素只有一个定时器执行,每次先清除之前的定时器
 clearInterval(obj.timer);

缓动动画原理
缓动动画就是让元素运动速度有所变化，最常用的是让速度慢慢停下来
思路：
1.让盒子每次移动的距离慢慢变小，速度就会慢慢落下来
2.核心算法：(目标值-现在的位置)/10 做为每次移动的距离步长
step = (target - obj.offsetleft) / 10;
3.停止的条件是：让当前盒子位置等于目标位置就停止定时器
4.注意步长值需要取整 
step = Math.ceil((target - obj.offsetleft) / 10);

匀速动画：就是 盒子当前的位置+固定的值
缓动动画：盒子当前的位置+变化值((目标值-现在的位置)/10)


动画函数添加回调函数
回调函数原理：函数作为一个参数，将这个函数作为参数传到另一个函数里面，当那个函数执行完之后，再执行传进去的这个函数，这个过程叫做回调
animate(obj, target，callback){
  clear(obj.timer);
  if(callback){callback()}
}
animate(div,500,function(){
   div.style.background-color:red;
})

回调函数写的位置：定时器结束的位置


动画函数封装到单独的JS文件里面