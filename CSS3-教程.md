# CSS 用于控制网页的样式和布局。CSS3 是最新的 CSS 标准。
## 圆角边框:border-radius
### border-radius:参数值可以为数值（px）/百分比
### 正方形的话数值是宽高的一半50%就是一个圆形
### 四个值：左上角border-top-left-radius右上角border-top-right-radius右下角border-bottom-right-radius左下角border-bottom-left-radius简写border-radius:10px 20px 30px 40px(顺时针)两个值的话是对角线
### 圆角矩形：让圆角的值是短边的一半即可

## 盒子阴影：box-shadow
### box-shadow:h-shadow(*水平阴影) v-shadow(*垂直阴影) blur(模糊距离) spread(阴影的尺寸) color(颜色) inset(将外部阴影outset改成内阴影)
### 不占空间，不影响其他盒子的排列
### box-shadow:0px 2px 4px 0px rgba(0,0,0,.1);
## 2D转换:转换(transform)是CSS3中具有颠覆性的特征之一，可以实现元素的位移，旋转，缩放等效果。移动：translate旋转：rotate缩放：scale（如果有多个变换用空格隔开）
### translate
### transform:translate(x,y);
### transform:translateX(n);
### transform:translateY(n);
### 重点：①对行内标签没有效果②移动是沿着X轴和Y轴移动的③百分比单位是相对于自身④最大的优点是不影响到其他元素的位置

### rotate是让元素在2维平面内顺时针旋转或者逆时针旋转
### transform:rotate(xxxdeg);(负值为逆时针)

### scale:缩放
### transform:scale(x,y);
### 重点：①x和y用逗号分隔②值都为1放大一倍无变化③小于一的值即为缩小④优势是可以设置转换中心点缩放，默认为中心点缩放的，而且不影响其他盒子
 
## 过渡动画：过渡（transition)是CSS3中具有颠覆性的特征之一，我们可以在不使用 Flash 动画或 JavaScript 的情况下，当元素从一种样式变换为另一种样式时为元素添加效果。
过渡动画： 是从一个状态 渐渐的过渡到另外一个状态
可以让我们页面更好看，更动感十足，虽然 低版本浏览器不支持（ie9以下版本） 但是不会影响页面布局。
我们现在经常和 :hover 一起 搭配使用。
### transition：过渡的属性 花费的时间（单位为s） 运动的曲线 何时开始（单位为s）；
### 如果要所有属性都变化过渡，写一个all就可以
### 谁做过渡给谁加
### transition：all 1s;

## 元素显示模式
### 
## 浮动
### 
## 定位
### 
## 阿里巴巴字体图标
### 