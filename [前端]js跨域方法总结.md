## 1.jsonp跨域
我们用ajax请求不同域的数据是不可以的。但是如果用script标签去引用一个不同域的js文件是可以的。所以jsonp的原理就是动态的创建一个script标签，去请求不同域的数据，数据内容可能是doSomeThing(["a", "b"])。在script标签的onload事件里回调业务function.

下面我简单模拟一个jsonp的实现代码
``` javascript
// jsonp的实现
var crossDomain = {
    data: null,
    callback: function(data) {
        this.data = data;
    },
    getJSON: function(url) {
        var target = this;
        var headTag = document.getElementsByTagName("head")[0];
        var scriptTag = document.createElement("script");
        
        var p = new Promise((resolve, reject)=>{
            scriptTag.onload = function() {
                resolve(target.data);
                headTag.removeChild(scriptTag);
            };
        });
        scriptTag.src = url;
        
        headTag.appendChild(scriptTag);
        
        return p;
    }
};
// 业务层面调用jsonp utility
function getJsonByCrossDomain(url) {
	crossDomain.getJSON(url).then(function(data) {
	    alert(data);
	});
}
```
``` html
<!-- 调用的时候在参数这里传入callback name，这里可以进一步将callback function name封装成通用名，比如?符号 -->
<input type="button" onclick="getJsonByCrossDomain('
      http://cross-domain-name/MockServer/ProductServiceServlet?method=crossDomain.callback')">
```
服务器端代码可能长这样
``` java
@WebServlet("/ProductServiceServlet")
public class ProductServiceServlet extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String method = request.getParameter("method");
		response.getWriter().append(method + "({\"products\":[{\"name\": \"apple\"}, {\"name\": \"apple2\"}]})");
	}
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
	}
}

```