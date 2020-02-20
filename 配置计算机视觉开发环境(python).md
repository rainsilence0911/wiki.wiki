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