# 安装 docker
~~~
apt -y update
apt -y install gnupg curl vim wget unzip  apt-transport-https ca-certificates software-properties-common

curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
~~~
# 安装redis
~~~
docker pull redis
docker run -p 6379:6379 --name redis -v /data/redis/data:/data -v /data/redis/redis.conf:/etc/redis/redis.conf -d redis:latest redis-server --requirepass "ssc82893388"
~~~

# 安装 mysql
~~~
docker pull mysql:5.7

docker run -d --name=mysql -v /data/mysql/log:/var/log/mysql -v /data/mysql/data:/var/lib/mysql -v /data/mysql/conf:/etc/mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql:5.7
~~~

# 安装 CooCare
~~~

docker run -d --name=coocare --network=host -v /data/coocare:/data registry.cn-shanghai.aliyuncs.com/smartlife-docker/coocare_release:latest /bin/bash /data/monitor.sh

~~~