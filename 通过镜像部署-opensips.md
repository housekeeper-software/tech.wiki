# 概述
~~~
如果不是阿里云服务器，先要配置下 /etc/apt/sources.list，比如用清华源，或者阿里源替换，否则很忙。  
如是阿里云主机，则不需要替换。
安装分为三个阶段，需要分步执行。因为中间需要手工创建数据库表，没有办法一次执行完成。  
~~~
# 构建基础环境  
~~~
先准备两个IP地址：  
1.公网ip，指的是服务器的公网ip地址  
2.内网ip，指的是服务器的内网ip地址，通过 ip addr查看。  
执行 ./setup 内网ip  公网ip
~~~
# 创建opensips数据表
~~~
docker exec -it sip /bin/bash
执行： opensipsdbctl create
根据提示操作，输入mysql数据库密码，然后两个yes即可
退出容器。
~~~
# 启动opensips
~~~
执行 ./start.sh
~~~

# 添加测试账号
~~~
docker exec -it sip /bin/bash
opensipsctl add test001 ssc82893388
~~~