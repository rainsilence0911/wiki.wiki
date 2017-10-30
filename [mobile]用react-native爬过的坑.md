## 安装方法
### Prerequire
安装chrome
ios上安装xcode
windows上安装android开发环境和模拟器

### 安装步骤
1) npm install -g react-native-cli

2) react-native init {Project Name}

3) react-native run-ios --simulator "iIphone 7"

这里可能会报错：会报/usr/local这个文件夹没有访问权限，或者你Project的root目录没有权限。你可以用以下命令解决

```
sudo chown -R \`whoami\` /usr/local
```
注意，绝对不要用root用户去执行3)中的命令，会导致黑屏。

### 调试方法
cmd+d后选择remote js debugging。直接可以用chrome来进行调试