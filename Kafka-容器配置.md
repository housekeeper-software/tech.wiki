#  第一步
~~~
docker pull wurstmeister/zookeeper

docker pull wurstmeister/kafka
~~~

# 第二步
~~~
server.properties:
port=9092
advertised.host.name=192.168.180.70
log.dirs=/kafka/kafka-logs-1
advertised.port=9092
zookeeper.connect=192.168.180.70:2181
broker.id=-1
auto.create.topics.enable=true
offsets.topic.replication.factor=1
default.replication.factor=1

~~~
# 第三步
~~~
log4jproperties
log4j.rootLogger=INFO, stdout
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d %p [%c] - %m%n

~~~

# 第四步
~~~
consumer.properties
group.id=hp_coocare
~~~

# 第五步
~~~
docker run -d --name zookeeper -p 2181:2181 -v /home/zookeeper/data:/data -v /home/zookeeper/log:/datalog zookeeper


docker run -d --name kafka --publish 9092:9092 \
--link zookeeper \
--env KAFKA_ZOOKEEPER_CONNECT=192.168.180.70:2181 \
--env KAFKA_ADVERTISED_HOST_NAME=192.168.180.70 \
--env KAFKA_ADVERTISED_PORT=9092  \
--env KAFKA_LOG_DIRS=/kafka/kafka-logs-1 \
-v /home/kafka/logs:/kafka/kafka-logs-1  \
-v /home/kafka/config:/opt/kafka/config \
wurstmeister/kafka
~~~