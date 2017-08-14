# Approach 1 减少图片请求
下面的方法都是为了减少图片的数量从而减少请求图片的request。在http2的服务器上，可能性能提升并不会那么明显。
## 图片地图
``` html
<img usemap="#map1" border="0" src="/images/imagemap.gif?t=1502694027">
<map name="map1">
  <area shape="rect" coords="0,0,31,31" 
      href="javascript:alert('Home')" title="Home">
  <area shape="rect" coords="36,0,66,31" 
      href="javascript:alert('Gifts')" title="Gifts">
  <area shape="rect" coords="71,0,101,31" 
      href="javascript:alert('Cart')" title="Cart">
  <area shape="rect" coords="106,0,136,31" 
      href="javascript:alert('Settings')" title="Settings">
  <area shape="rect" coords="141,0,171,31" 
      href="javascript:alert('Help')" title="Help">
</map>
```
这样可以用一张图片，将五个按钮的图片都包括在其中。缺点是采用手工的方式很难维护坐标值，除了矩形外几乎无法定义其他形状

## Css sprites(雪碧图)
用css中提供的background-position来扫描图片中的位置。
``` html
<div style="background-image: url('a_lot_of_imgs.gif'); 
     background-position: -260px -90px; width: 26px; height: 24px"/>
```

## inline-picture 内联图片
通过使用data: URL模式可以在web页面中包含图片但无需任何额外的http请求。

格式如下：
```
data：[<mediatype>][;base64],<data>
```
**可以采用html canvas api导出data格式的图片。**
``` javascript
var canvas = document.getElementById("canvas");
//"image/png"
console.log(canvas.toDataURL());
//"image/jpeg"
console.log(canvas.toDataURL("image/jpeg")); 
```

# Approach 2 合并脚本和样式表
一般来说，将脚本和样式表直接放在html中是最节约Http请求的。纯粹而言，内联css和脚本速度是最快的。但是现实中，外联会获得更高的性能。这是因为：
1. 外联css和脚本将会有机会被浏览器缓存起来。
2. 动态的Html页面一般不会被配置为可缓存项。

另外，外联css和脚本能够提高组件的重用率

