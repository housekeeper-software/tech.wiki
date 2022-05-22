# 安装
~~~
brew install jenkins，以当前用户运行，用起来比较方便
不要通过安装包安装，否则有权限的问题需要解决
~~~

# nasm,yasm
~~~
如交叉编译 x264,ffmepg等，需要启动汇编编译。此刻
brew install nasm
brew install yasm
但是jenkins编译的时候，x264找不到nasm，可能的原因是系统里有个较旧的版本在/usr/bin目录下，
导致x264 configure找错了地方。
我们可以在
vim ~/.bashrc
alias nasm=/usr/local/bin/nasm
alias yasm=/usr/local/bin/yasm
保存
source ~/.bashrc
重新进入编译。应该可行
如果不编译模拟器，则不会有这些麻烦
~~~

# 需要安装的其他编译工具
~~~
brew install automake nasm subversion libtool pkg-config autoconf cmake yasm
~~~