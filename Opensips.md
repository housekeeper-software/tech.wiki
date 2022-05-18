# 查看opensips版本 
https://www.cnblogs.com/initialjiang/p/13492981.html

https://blog.csdn.net/sinat_20184565/article/details/85255213

# 删除悬空镜像
docker rmi $(docker images -f "dangling=true" -q)

# install mysql-client
wget https://repo.mysql.com//mysql-apt-config_0.8.22-1_all.deb
https://www.claudiokuenzler.com/blog/1197/mysql-apt-repository-error-signature-verification-public-key

https://www.nb6.top/2021/03/debian-10-mysql-5.7/

RUN mkdir /home/opensips
RUN cd /home/opensips && wget https://opensips.org/pub/opensips/2.4.11/opensips-2.4.11.tar.gz


 mysql-community-client mysql-community-server


# opensips 一个配置
https://www.cnblogs.com/initialjiang/p/13449745.html


docker build --network=host -t sip:2.4 .  
docker run -dit --name=sip --network=mynet --ip 172.18.12.1 -p 25060:25060 -p 18888:18888 -p 18889:18889 -p 18888:18888/udp sip:2.4 /bin/bash

#python3, python3-distutils python3.7-dev

 libnetfilter-conntrack-dev 

https://blog.csdn.net/lvwx369/article/details/120748676


