# 概述
~~~
如果不是阿里云服务器，先要配置下 /etc/apt/sources.list，比如用清华源，或者阿里源替换，否则很忙。  
如是阿里云主机，则不需要替换。
安装分为三个阶段，需要分步执行。因为中间需要手工创建数据库表，没有办法一次执行完成。  
如果阿里云docker无法安装，可以从这里安装：  
https://mirrors.tuna.tsinghua.edu.cn/help/docker-ce/
~~~
# 构建基础环境  
~~~
先准备公网ip地址，指的是服务器的公网ip地址   
执行 ./setup 公网ip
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
docker exec sip sh -c "opensipsctl add test001 ssc82893388"
~~~