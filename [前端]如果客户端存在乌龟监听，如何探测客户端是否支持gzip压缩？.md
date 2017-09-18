# Background

为了提升网站的性能，客户端一般会发送Accept-Encoding: gzip来证明自己支持gzip压缩。从而减少http带宽的消耗以提高response性能。服务器端收到Accept-Encoding请求后，会将发送内容编码，在http返回头上加入 Content-Encoding。

但是，我们发现，有很多(大概15%以上)的客户端会有`乌龟监听`。即发送过来的请求不带Accept-Encoding，或者被篡改成其他的。比如xxx-Encoding。这是由一些web代理，或者防火墙造成的。因为探测response内容是cpu密集型任务。对于防火墙来说探测一个不编码的内容要比编码的要快。但是对于用户来说，网页反应变慢了。

# Solution
这里我介绍一种不使用Accept-Encoding也可以Detect客户端是否支持gzip压缩的方法。具体思路很简单，在打开初始页面的时候，在页面的底部插入一个iframe，src指向后台的一个service
``` html
<html>
<body>
<!--
Some html layout code write in here
-->
...

<iframe src="../DetectServlet"></iframe>
</body>
</html>
```
后台service返回gzip压缩后的内容(这里用java servlet实现)，如果支持gzip压缩，就会在cookie中加入一个key。如果不支持，就会返回一堆乱码(即键值不会加入到cookie中)
``` java
package org.gzip.compression.servlet;

import java.io.IOException;
import java.io.OutputStream;
import java.util.zip.GZIPOutputStream;
import java.io.ByteArrayOutputStream;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/DetectServlet")
public class DetectServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        process(request, response);
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        process(request, response);
    }
	
    protected byte[] encode(String input) throws IOException {
        try (ByteArrayOutputStream out = new ByteArrayOutputStream(); GZIPOutputStream stream = new GZIPOutputStream(out)) {
            stream.write(input.getBytes());
            stream.finish();
            stream.flush();
            return out.toString().getBytes();
        }
    }
	
    protected void process(HttpServletRequest request, HttpServletResponse response) throws IOException {
	    
        StringBuilder html = new StringBuilder();
        html.append("<html><body><script>")
            .append("document.cookie = \"supports_gzip=1\"")
            .append("</script></body></html>");
        // 返回头加上Content-Encoding，将内容编码，如果客户端支持gzip解压缩，则会在cookie中加入一个键值。
        response.setHeader("Content-Encoding", "gzip");
        OutputStream out = response.getOutputStream();
        out.write(encode(html.toString()));
        out.flush();
    }
}
```