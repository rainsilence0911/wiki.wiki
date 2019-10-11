## 1.jsonp跨域
我们用ajax请求不同域的数据是不可以的。但是如果用script标签去引用一个不同域的js文件是可以的。所以jsonp的原理就是动态的创建一个script标签，去请求不同域的数据，数据内容可能是doSomeThing(["a", "b"])。在script标签的onload事件里回调业务function.

下面我简单模拟一个jsonp的实现代码
``` javascript
// transport.js
// jsonp的实现
export default {
  jsonp: function(url) {
    return new Promise((resolve, reject) => {
      var callbackName = `callback_${new Date().getTime()}_${Math.floor(Math.random() * 100000)}`;
      var script = document.createElement('script');
      script.type = "text/javascript";
      script.src = `${url}?callback=${callbackName}`;

      var responseContainer;
      window[callbackName] = function(response) {
        responseContainer = response;
      };

      script.onload = function() {
        resolve(responseContainer);
        responseContainer = undefined;
        delete window[callbackName];
        document.removeChild(script);
      };
      document.body.appendChild(script);
    });
  }
};

// 业务层面调用jsonp utility
import transport from "transport";
function getJsonByCrossDomain(url) {
	transport.jsonp(url).then(function(data) {
	    alert(data);
	});
}
```
``` html
<input type="button" onclick="getJsonByCrossDomain('
      http://cross-domain-name/MockServer/ProductServiceServlet')">
```
服务器端代码可能长这样
``` java
@WebServlet("/ProductServiceServlet")
public class ProductServiceServlet extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String method = request.getParameter("callback");
		response.getWriter().append(method + "({\"products\":[{\"name\": \"apple\"}, {\"name\": \"apple2\"}]})");
	}
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
	}
}

```
## 2.通过修改document.domain来跨子域
浏览器都有一个同源策略，其限制之一就是第一种方法中我们说的不能通过ajax的方法去请求不同源中的文档。 它的第二个限制是浏览器中不同域的框架之间是不能进行js的交互操作的。有一点需要说明，不同的框架之间（父子或同辈），是能够获取到彼此的window对象的，但蛋疼的是你却不能使用获取到的window对象的属性和方法(html5中的postMessage方法是一个例外，还有些浏览器比如ie6也可以使用top、parent等少数几个属性)，总之，你可以当做是只能获取到一个几乎无用的window对象。比如，有一个页面，它的地址是http://www.example.com/a.html  ， 在这个页面里面有一个iframe，它的src是http://example.com/b.html, 很显然，这个页面与它里面的iframe框架是不同域的，所以我们是无法通过在页面中书写js代码来获取iframe中的东西的：
``` javascript
<script>
function onFrameLoad() {
    var iframe = document.getElementById("frame");
    var win = iframe.contentWindow;
    var doc = win.document; // 这里如果是不同域，则无法获取到
    var name = win.name;    // 这里如果是不同域，则无法获取到
}
</script>
<body>
<iframe src="不同域的url" id="frame" onload="onFrameLoad()">
</body>
```

这个时候，document.domain就可以派上用场了，我们只要把http://www.example.com/a.html 和 http://example.com/b.html这两个页面的document.domain都设成相同的域名就可以了。但要注意的是，document.domain的设置是有限制的，我们只能把document.domain设置成自身或更高一级的父域，且主域必须相同。例如：a.b.example.com 中某个文档的document.domain 可以设成a.b.example.com、b.example.com 、example.com中的任意一个，但是不可以设成 c.a.b.example.com,因为这是当前域的子域，也不可以设成baidu.com,因为主域已经不相同了。

在页面 http://www.example.com/a.html和http://www.example.com/b.html 中设置document.domain:
```
document.domain = "example.com";
```
这样我们就可以通过js访问到iframe中的各种属性和对象了。

不过如果你想在http://www.example.com/a.html 页面中通过ajax直接请求http://example.com/b.html 页面，即使你设置了相同的document.domain也还是不行的，所以修改document.domain的方法只适用于不同子域的框架间的交互。如果你想通过ajax的方法去与不同子域的页面交互，除了使用jsonp的方法外，还可以用一个隐藏的iframe来做一个代理。原理就是让这个iframe载入一个与你想要通过ajax获取数据的目标页面处在相同的域的页面，所以这个iframe中的页面是可以正常使用ajax去获取你要的数据的，然后就是通过我们刚刚讲得修改document.domain的方法，让我们能通过js完全控制这个iframe，这样我们就可以让iframe去发送ajax请求，然后收到的数据我们也可以获得了。

## 3.使用window.name来进行跨域
window对象有个name属性，该属性有个特征：即在一个窗口(window)的生命周期内,窗口载入的所有的页面都是共享一个window.name的，每个页面对window.name都有读写的权限，window.name是持久存在一个窗口载入过的所有页面中的，并不会因新页面的载入而进行重置。
这种方法的工程化方法和原理与jsonp非常类似。与jsonp不同的是，这种方法不需要传递callback方法名。一般是创建一个iframe作为代理去请求数据，返回的数据中将window.name修改掉，在iframe的onload事件中取得新的window.name(返回的数据)

注意，window.name的值只能是字符串的形式，这个字符串的大小最大能允许2M左右甚至更大的一个容量，具体取决于不同的浏览器，但一般是够用了。

## 4.使用HTML5中新引进的window.postMessage方法来跨域传送数据
window.postMessage(message,targetOrigin)  方法是html5新引进的特性，可以使用它来向其它的window对象发送消息，无论这个window对象是属于同源或不同源，目前IE8+、FireFox、Chrome、Opera等浏览器都已经支持window.postMessage方法。

调用postMessage方法的window对象是指要接收消息的那一个window对象，该方法的第一个参数message为要发送的消息，类型只能为字符串；第二个参数targetOrigin用来限定接收消息的那个window对象所在的域，如果不想限定域，可以使用通配符 *  。

需要接收消息的window对象，可是通过监听自身的message事件来获取传过来的消息，消息内容储存在该事件对象的data属性中。

上面所说的向其他window对象发送消息，其实就是指一个页面有几个框架的那种情况，因为每一个框架都有一个window对象。在讨论第二种方法的时候，我们说过，不同域的框架间是可以获取到对方的window对象的，而且也可以使用window.postMessage这个方法。下面看一个简单的示例，有两个页面

a页面
``` html
<script>
function onFrameLoaded() {
    var iframe = document.getElementById("frame");
    var win = iframe.contentWindow;
    win.postMessage("abcd");
</script>
<iframe src="<cross-domain-url>" id="frame" onload="onFrameLoaded()">
```
b页面
``` html
<script>
window.onmessage = function(e) {
    var event = e || window.event;
    alert(event.data);//跨域的数据
};
</script>
```
优点是接收方可以指定域名白名单，缺点是低端浏览器比如IE6、IE7不支持，所以用不用还得根据实际需要来决定。

## 5.CORS(Cross-Origin Resource Sharing)
CORS（Cross-Origin Resource Sharing，跨源资源共享）是W3C 的一个工作草案，定义了在必须访问跨源资源时，浏览器与服务器应该如何沟通。CORS 背后的基本思想，就是使用自定义的HTTP 头部让浏览器与服务器进行沟通，从而决定请求或响应是应该成功，还是应该失败。实现此功能非常简单，只需由服务器发送一个响应标头即可。
```
Access-Control-Allow-Origin: *
```
*这里可以由任意的域名代替。(白名单)

## 注意点
可以用HTTP响应头中的X-Frame-Options=sameorigin来禁止客户端使用iframe来进行跨域

使用 X-Frame-Options 有三个可选的值：

* DENY：浏览器拒绝当前页面加载任何Frame页面
* SAMEORIGIN：frame页面的地址只能为同源域名下的页面
* ALLOW-FROM：origin为允许frame加载的页面地址
