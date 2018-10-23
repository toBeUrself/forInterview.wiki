**什么是Viewport**

手机浏览器是把页面放在一个虚拟的“窗口”（viewport）中，通常这个虚拟的“窗口”（viewport）比屏幕宽，这样就不用把每个网页挤到很小的窗口中，也不会破坏没有针对手机浏览器优化的网页的布局，用户可以通过平移和缩放来看网页的不同部分。移动版的 Safari 浏览器最新引进了viewport 这个 meta tag，让网页开发者来控制 viewport 的大小和缩放，其他手机浏览器也基本支持

**Viewport基础**

_一个常用的针对移动网页优化过的页面的 viewport meta 标签大致如下_
1. **width**:  控制viewport的大小，可以指定一个值，如600， 或者特殊的值，如device-width为设备的宽度（单位是缩放为100%的CSS的像素）
2. **height**:  和width相对应，指定高度
3. **initial-scale**:  初始缩放比例，页面第一次加载时的缩放比例
4. **maximum-scale**:  允许用户缩放到的最大比例，范围从0到10.0
5. **minimum-scale**:  允许用户缩放到的最小比例，范围从0到10.0
6. **user-scalable**:  用户是否可以手动缩放，值可以是：①yes、 true允许用户缩放；②no、false不允许用户缩放

**Viewport的使用**

_在head标签里面加入meta标签_

`<meta name="viewport" content="width=device-width,initial-scale=1,minimum-scale=1,maximum-scale=1,user-scalable=no" />`

这段代码的意思是，让viewport的宽度等于物理设备上的真实分辨率，不允许用户缩放。一都主流的web app都是这么设置的，它的作用其实是故意舍弃viewport，不缩放页面，这样dpi肯定和设备上的真实分辨率是一样的，不做任何缩放，网页会因此显得更细腻
