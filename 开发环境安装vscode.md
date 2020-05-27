## Step1 安装golang

## Step2 安装vscode，并建立一个go文件。这时vscode会跳出vscode的go插件

## Step3 给vscode设置gopath
File->preferences->settings
弹出的框中输入gopath

Edit in settings.json
弹出以下设置
```
{
    "go.gopath": "输入你的gopath路径"
}
```

## Step 4 给系统设置环境变量
GOPATH的目录结构为：
```
GOPATH
|-bin
|-pkg
|-src
```
GOBIN: $GOPATH/bin

## Step5 安装vscode go插件所需要用到的一系列工具
```
Installing github.com/mdempsky/gocode FAILED
Installing github.com/uudashr/gopkgs/v2/cmd/gopkgs FAILED
Installing github.com/ramya-rao-a/go-outline FAILED
Installing github.com/acroca/go-symbols FAILED
Installing golang.org/x/tools/cmd/guru FAILED
Installing golang.org/x/tools/cmd/gorename FAILED
Installing github.com/cweill/gotests/... FAILED
Installing github.com/fatih/gomodifytags FAILED
Installing github.com/josharian/impl FAILED
Installing github.com/davidrjenni/reftools/cmd/fillstruct FAILED
Installing github.com/haya14busa/goplay/cmd/goplay FAILED
Installing github.com/godoctor/godoctor FAILED
Installing github.com/go-delve/delve/cmd/dlv FAILED
Installing github.com/stamblerre/gocode FAILED
Installing github.com/rogpeppe/godef FAILED
Installing github.com/sqs/goreturns FAILED
Installing golang.org/x/lint/golint FAILED
```
你会发现自动安装的全部失败，好，我们一个个来
### gocode
```
cd $gopath/src
mkdir github.com
cd github.com
mkdir mdempsky
git clone github.com/mdempsky/gocode
cd gocode
go install
```
这时，报了以下错误
```
internal\cache\importer.go:15:2: cannot find package "golang.org/x/tools/go/gcexportdata" in any of:
        c:\go\src\golang.org\x\tools\go\gcexportdata (from $GOROOT)
        C:\workspace\go_path\src\golang.org\x\tools\go\gcexportdata (from $GOPATH)
        C:\Go\src\golang.org\x\tools\go\gcexportdata
```


