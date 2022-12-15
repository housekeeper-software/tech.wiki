# 用途
websocket proxy由c++语言编写，底层基于libwebsockets和libzeromq两个库构建。其目的是接受客户端的websocket连接，并将消息通过
zeromq转发给后端。后端也可以通过zeromq向 websocket proxy发送消息，最终消息会写入客户端。  
websocket proxy 自定义了一种基于Protocol Buffer协议，此协议在zeromq上进行传输。websocket proxy和后端都必须按照此种协议进行交换信息。  

# 架构图
![](https://github.com/housekeeper-software/tech/blob/main/zeromq.drawio.svg)
# 自定义 Protocol Buffer协议
~~~

syntax = "proto3";

package protocol;

option optimize_for = LITE_RUNTIME;

message MQMessage{
	string id = 1;  //连接标识
	uint32 type = 2;  //消息类型，如下定义
        bool ack = 3;  //是否是回复消息，这个由zeromq定义的消息模式，我们使用 REQ/REP简单模型，回复包置ack=true
	string extension = 4; //传输扩展消息，一般打包成json，websocket proxy第一个包会打包额外的信息给后端，见下文
	bytes payload = 5; //这里透传客户端的消息内容。
}
其中 type 定义如下：  
enum ZMQProtocol {
 ZMQ_TYPE_MESSAGE,
 ZMQ_TYPE_BROADCAST,
 ZMQ_TYPE_KILL,
 ZMQ_TYPE_OFFLINE
};

websocket proxy转给后端的第一个包中的 extension: 
{"address":"","time":double}
address:是设备端真实ip ,time:是上线时间，unix时间格式。
~~~

# ZMQProtocol 详解
~~~
enum ZMQProtocol {
 ZMQ_TYPE_MESSAGE,
 ZMQ_TYPE_BROADCAST,
 ZMQ_TYPE_KILL,
 ZMQ_TYPE_OFFLINE
};
websocket proxy传给后端的消息中只有如下两种类型：  
ZMQ_TYPE_MESSAGE:消息包，正文在 payload中  
ZMQ_TYPE_OFFLINE:客户端掉线通知，没有正文
后端给websocket proxy的消息类型如下：  
ZMQ_TYPE_MESSAGE:正常的消息，websocket proxy将转发给客户端 
ZMQ_TYPE_BROADCAST:广播消息，websocket proxy将转发给所有在线的客户端
ZMQ_TYPE_KILL:后端希望踢掉某个客户端连接
~~~

# 配置容器  
~~~

~~~