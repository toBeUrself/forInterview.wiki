### 盒子模型简介

_一个盒子包括content(实际内容)、border(边框)、padding(内边距)和margin(外边距)_

**两种盒子模型**

1. IE盒子模型

_盒子模型的宽高 = content + padding 乘 2 + border 乘 2_

2. 标准模型

_盒子模型的宽高 = content_

**css如何设置两种模型**

_这里用css3的属性 box-sizing_

`box-sizing: content-box; //标准模型`

`box-sizing: border-box;  //IE模型`