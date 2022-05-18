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


FROM debian:10 as builder
USER root

ENV DEBIAN_FRONTEND noninteractive

ENV APT_KEY_DONT_WARN_ON_DANGEROUS_USAGE=1

COPY sources.list /etc/apt/sources.list

RUN apt-get update && \
    apt-get -y install apt-utils gnupg ca-certificates wget curl

# for install mediaproxy
RUN wget -O /etc/apt/trusted.gpg.d/agp-debian-key.gpg http://download.ag-projects.com/agp-debian-key.gpg
RUN echo "\ndeb http://ag-projects.com/debian unstable main" >> /etc/apt/sources.list
RUN echo "deb-src http://ag-projects.com/debian unstable main\n" >> /etc/apt/sources.list

# for install mysql client    
COPY mysql.list /etc/apt/sources.list.d
COPY RPM-GPG-KEY-mysql-2022 /home
RUN  apt-key add /home/RPM-GPG-KEY-mysql-2022

RUN apt-get update && \
    apt-get -y install  procps net-tools build-essential autoconf automake libtool bzip2 unzip pkg-config bison flex libncurses5 libncurses5-dev vim libssl-dev mysql-client libmysqlclient-dev python3  python3-dev libnfnetlink-dev libmnl-dev libip4tc-dev iptables-dev libnetfilter-conntrack-dev python3-application python3-gnutls


    



    


python3-application http://download.ag-projects.com/others/  
python3-gnutls http://download.ag-projects.com/others/  
python3-twisted  
python3-zope.interface  
    



    
