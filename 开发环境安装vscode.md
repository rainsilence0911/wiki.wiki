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
golang.org/x这些包比较神奇，是不可以通过go get拿到的。需要在github的同名包下拿

同名地址为：https://github.com/golang

我们输入
```
cd $GOPATH\src\
mkdir golang
cd golang.org
mkdir x
git clone https://github.com/golang/tools.git
```

再次在刚才的地方go install，你可以看到$GOPATH/bin下生成了gocode.exe

### gopkgs
浏览器打开github.com/uudashr/gopkgs/
```
cd $GOPATH\src\
mkdir github.com
cd github.com
mkdir uudashr
cd uudashr
git clone https://github.com/uudashr/gopkgs.git
```
gopkgs因为用了go mod，需要开启代理
```
Go 1.13
go env -w GOPROXY=https://goproxy.cn,direct
不使用代理的库
go env -w GOPRIVATE=*.gitlab.com

Go < 1.13
linux
export GO111MODULE=on
win
set GO111MODULE=on

设置代理
不开 go mod 代理不生效

linux
export GOPROXY=https://goproxy.cn
win
set GOPROXY=https://goproxy.cn
```

代理设置完后，进入v2/cmd/
```
go install .\gopkgs\
```
你会发现bin下多出一个gopkgs.exe

### go-outline
创建文件夹$GOPATH/src/github.com/ramya-rao-a

git clone https://github.com/ramya-rao-a/go-outline.git

进入go-outline直接 go install

### go-symbols
创建文件夹$GOPATH/github.com/acroca/

git clone https://github.com/acroca/go-symbols.git

进入go-symbols直接 go install

### guru
进入$gopath\src\golang.org\x\tools\cmd\guru直接go install

### gorename
进入$gopath\src\golang.org\x\tools\cmd\gorename直接go install

### gotests
创建$go_path\src\github.com\cweill文件夹

git clone https://github.com/cweill/gotests.git

直接go install

### reftools
```
navigator to https://github.com/davidrjenni/reftools/ and git clone
cd go_path\src\github.com\davidrjenni\reftools\cmd\fillstruct
go install
```

### goplay
go get -u github.com/haya14busa/goplay


