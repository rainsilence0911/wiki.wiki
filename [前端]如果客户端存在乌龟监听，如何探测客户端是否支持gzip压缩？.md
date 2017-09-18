# Background

为了提升网站的性能，客户端一般会发送Accept-Encoding: gzip来证明自己支持gzip压缩。从而减少http带宽的消耗以提高response性能。服务器端收到Accept-Encoding请求后，会将发送内容编码，在http返回头上加入 Content-Encoding。

但是，我们发现，有很多(大概15%以上)的客户端发送过来的请求不带Accept-Encoding，或者被篡改成其他的。比如xxx-Encoding。这是由一些web代理，或者防火墙造成的。因为探测response内容是cpu密集型任务。对于防火墙来说探测一个不编码的内容要比编码的要快。但是对于用户来说，网页反应变慢了。

# Solution
这里我介绍一种不使用Accept-Encoding也可以Detect客户端是否支持gzip压缩的方法。具体思路很简单，将
