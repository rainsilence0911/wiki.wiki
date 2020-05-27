## 环境
如果你用的是vscode可以在settings.json中增加以下代码，这样保证编译syscall/js不报错
```
{
    "go.gopath": "${你机器的GOPATH}",
    "go.formatTool": "goimports",
    "go.toolsEnvVars": {
        "GOOS": "js",
        "GOARCH": "wasm"
    }
}
```

## GO部分

搞个简单的example
``` go
package main

import (
	"fmt"
	"syscall/js"
)

func foo(_ js.Value, args []js.Value) interface{} {
	fmt.Println("hellow wasm")
	fmt.Println(args)
	return nil
}

func main() {
	// 将golang中foo函数注入到window.foo中
	js.Global().Set("foo", js.FuncOf(foo))
	// 将100注入到 window.value中
	js.Global().Set("value", 100)
	select {}
}
```

linux上可以直接编译
```
GOOS=js GOARCH=wasm go build -o test.wasm main.go
```
windows上需要配置环境变量再go build

## JS调用方
将GOROOT/misc/wasm/wasm_exec.js导入html页面
``` html
<script type="text/javascript" src="%PUBLIC_URL%/wasm_exec.js"></script>
<script type="text/javascript">
    const go = new Go();
    WebAssembly.instantiateStreaming(fetch("%PUBLIC_URL%/test.wasm"), go.importObject).then((result) => {
        go.run(result.instance);
    });
</script>
```
在控制台输入调用foo(1, 2, 3)就可以看到效果

