## windows
需要安装以下内容
1. python 3.7 + pip
2. opencv 
```
pip install opencv-python==3.4.2.16 -i "https://pypi.doubanio.com/simple/"
pip install opencv-contrib-python==3.4.2.16 -i "https://pypi.doubanio.com/simple/"
```
3. tensorflow
```
pip install tensorflow-gpu==1.14 -i "https://pypi.doubanio.com/simple/"
```
4. cuda/cudnn
```
注意tensorflow只支持10.0的cuda
地址：
https://developer.nvidia.com/cuda-10.0-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exelocal

这步需要注册账号
https://developer.nvidia.com/rdp/form/cudnn-download-survey
```

## Macbook
mac上已经安装了python3，但是同时也安装了python2.直接打python命令出来的是python2，要打python3才会出来python3

针对这点，需要对python进行重命名
```
vim ~/.bash_profile
在打开的编辑器里打
alias python="/usr/local/bin/python3"
:wq
source ~/.bash_profile
```

安装pip
```
# python2
sudo easy_install pip

# python3
curl https://bootstrap.pypa.io/get-pip.py | python3
```

安装opencv
```
pip install opencv-python==3.4.2.16 -i "https://pypi.doubanio.com/simple/"
pip install opencv-contrib-python==3.4.2.16 -i "https://pypi.doubanio.com/simple/"
```

安装tensorflow
```
貌似在mac上没有对应的gpu版本
所以我装了cpu版本的
pip install tensorflow==1.14 -i "https://pypi.doubanio.com/simple/"
```