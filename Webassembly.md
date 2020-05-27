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

