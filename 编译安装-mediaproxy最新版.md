# 参考
~~~
http://mediaproxy.ag-projects.com/installation-guide/
https://blog.csdn.net/lvwx369/article/details/120748676
~~~

# 安装编译环境
~~~
apt install libnetfilter-conntrack-dev
apt install libmnl-dev
apt install libiptc-dev
apt install python3-dev
apt install darcs
apt install python3-pip
pip3 install python-application
pip3 install future
~~~

# 下载源码
~~~
darcs get http://devel.ag-projects.com/repositories/mediaproxy
cd mediaproxy
darcs pull -a
python3 setup.py install

~~~

# 安装服务
~~~
cd mediaproxy
cp debian/mediaproxy-relay.service /etc/sytemd/system
systemctl enable mediaproxy-relay
systemctl restart mediaproxy-relay
然后杀掉 media-dispatcher，我们不用
~~~

# 从 apt 安装
~~~
''' to /etc/apt/sources.list
deb http://ag-projects.com/debian buster main
deb-src http://ag-projects.com/debian buster main
'''
wget -O /etc/apt/trusted.gpg.d/agp-debian-key.gpg http://download.ag-projects.com/agp-debian-key.gpg
apt update
apt isntall mediaproxy-common mediaproxy-dispatcher mediaproxy-relay mediaproxy-web-sessions
~~~
