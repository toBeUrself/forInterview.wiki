**返回结果对比**

_一个接受一个tag name的参数，另外一个接受一个css selector。这两个方法最大的不同点是，getElementsByTagName返回的是一个**动态**的NodeList而querySelectorAll返回的是一个**静态**的NodeList_

**速度对比**

_getElementsByTagName要比querySelectorAll要快很多_

_**原因：**动态的NodeList返回的更快是因为不需要获取这个节点的所有信息，而静态的需要_

[参考](https://www.cnblogs.com/childsplay/p/5527999.html)
