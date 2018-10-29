1. **内联方式：**_直接在HTML标签中的style属性中添加样式_
2. **嵌入方式：**_在HTML头部中的style标签下书写css代码_
3. **链接方式：**_使用HTML头部的head标签引入外部的css文件_
4. **导入方式：**_使用css规则引入外部css文件 @import url(style.css);_

**link和import两种方式对比**

_两者都是外部引用CSS的方式，但是存在以下区别_

1. link是XHTML标签，除了加载CSS外，还可以定义RSS等其他事务；@import属于CSS范畴，只能加载CSS
2. link引用CSS时，在页面载入时同时加载；@import需要页面网页完全载入以后加载
3. link是XHTML标签，无兼容问题；@import是在CSS2.1提出的，低版本的浏览器不支持
4. link支持使用Javascript控制DOM去改变样式；而@import不支持