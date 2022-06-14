# 准备环境
~~~
OS: debian 10
network: 静态IP
可以连接互联网
~~~

# 安装文件
~~~
安装文件有两个包构成： 
1. install.tar.gz ,这里是安装脚本以及redis，mysql的基本配置
2. pack包，这个包由服务器开发部门提供，其中包含jar包和 application.yml。每次服务器版本更新，需要更换这个包
~~~

# install.tar.gz文件说明
~~~
比如安装目录设置为 /root,则展开之后的文件布局为:
deamon.json : 阿里云docker加速，这个文件被复制到 /etc/docker目录下
dockerfile  : 制作web server 的docker 文件
init.sql    : 初始化mysql
jdk-8u221-linux-x64.tar.gz  ： jdk安装包
my.conf     ：mysql的配置文件
redis.conf  : redis配置文件
setup-server-with-db.sh    ：安装包含redis，mysql
sources.list: debian清华源
upgrade-server.sh  : 升级脚本
setup-server-no-db.sh ：最小化安装脚本，不包含redis，mysql
setup-db.sh ：仅仅安装mysql , redis ，实际项目上的部署，mysql和redis是独立服务器部署
~~~

# pack包
~~~
pack包由研发部门提供，可以以任意方式压缩。安装时需要解压到服务器上的某个目录，比如 /package目录
此刻，这个目录下至少有一个 jar包，一个application.yml文件
~~~

# 完全安装，包含mysql,redis
~~~
首次安装使用 setup-server-with-db
具体命令行：
./setup-server-with-db.sh /package 192.168.180.3 19999
总计需要三个参数:
1. /package 就是jar所在的目录名
2. 192.168.180.3 ：就是本机ip
3. 19999:就是web server侦听的端口
~~~

# 最小化安装，不包含mysql，redis
~~~
首次安装使用 setup-server-no-db.sh
具体命令行：
./setup-server-no-db.sh /package 192.168.180.3 19999
总计需要三个参数:
1. /package 就是jar所在的目录名
2. 192.168.180.3 ：就是redis,mysql所在服务器的ip地址
3. 19999:就是web server侦听的端口
~~~

# 升级
~~~
将新的package解压到服务器的某个目录，比如/upgrade
./upgrade-server.sh /upgrade 192.168.180.3 19999
三个参数的意义同上所示
~~~

# 安装mysql，redis
~~~
需要文件:
daemon.json
init.sql
my.conf
redis.conf
sources.list

执行  ./setup-db.sh
~~~

# application.yml
~~~
yml中有几个地方需要替换为宏变量:
server:
  port: {port}
  max-http-header-size: 10240

url: jdbc:mysql://{ip}:3306/entrance_guard?useUnicode=true&characterEncoding=utf-8&useSSL=false&serverTimezone=Asia/Shanghai
  redis:
    host: {ip}
~~~

# redis
~~~
#daemonize yes
以上这句话必须被注释掉，容器运行不支持 daemon方式
~~~
