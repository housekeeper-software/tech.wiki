# JSON格式
~~~
{
"cmd":"offer", #表示命令类型
"from":"1",  #发送者的id
"to":"2", #接收者的id
"sessionId":"1212", #本次会话标识
"payload":"", #根据cmd不同，意义也不同，可以是sdp,ice,message... ，这里是base64 编码
"server":"", #一定表示ice server list 字符串 , 这里是base64编码
"userAgent":"android", #平台标识
"timestamp":"2023-05-17T05:52:01.123Z", #消息发送时间,ISO8601 format
"statusCode":0, #状态码，服务器可能设置错误码，比如对方不在线
}

server:只需要在offer的时候提供，其他命令无需提供。接收方应当使用此地址信息用于webrtc地址协商。 
发起方应当在呼叫时从服务器申请地址，否则存在账号过期的风险
~~~

# CMD枚举
~~~
const char kSDPOffer[] = "offer";  #相当于invite,此刻需要设置server,payload
const char kSDPAnswer[] = "answer"; #对方回复的sdp，此刻有效的是payload
const char kICECandidate[] = "candidate"; #转发ice candidate
const char kMessage[] = "message"; #传送自定义消息，消息在payload中
~~~

# statusCode
~~~
enum StatusCode {
 StatusOK = 0,
 StatusPeerOffline
};
~~~

# server
~~~
[
{
"ttl":121212,  #turn server的账号有效期，单位为秒，目前没用到 
"userName":"", #turn server的账号
"password":"", #turn server的密码
"urls":[
"stun:stun.l.google.com:19302" #服务器地址，可以是stun,也可以是turn
]
}
]
~~~
# 消息命令的payload格式约定
~~~
cmd: message
payload: 
{
 "type":"消息类型",
 "data":"", #消息正文
 "id":"标识本次命令的id",
 "ack":false/true,
 "result":0 #命令执行结果
}

type 有如下类型：
pickup:摘机
hangup:挂机
unlock:开锁
elevator:梯控，召梯:"data":"1", 授权:"data":"2"
text:文本消息,消息正文需要base64
~~~

# result可能取值
~~~
enum Result {
 ResultNone, #没有错误
 ResultBusy, #对方忙碌，无法接收
 ResultBadCredentials, #非法授权
 ResultNotAnswered, #没有应答
 ResultNotExist #session 不存在
 ResultPickupOtherDevice, #在其他设备上接听，可以在 data中给出具体哪个设备接听
};
~~~

# 拒绝接听的处理办法
~~~
对端收到 offer，但此刻不能接听，比如正在处理其他呼叫。可以通过 cmd=message，发送type:hangup，result:ResultBusy
~~~

# 协议传输
~~~
可以有两种方式：
1.通过 websocket，这个需要服务器支持，服务器可以部署在社区里，或者云端，根据场景而定。  
2.通过 udp 点对点发送。双方均需要侦听在 5080端口，发送消息直接往对方这个端口发送，从这个端口接收其他端的消息。
  同时，双方需要tcp侦听在5080端口，方便对方快速测试是否在线 
一般来说，室内机和室外机两种方式同时支持（除非是不支持点对点连接的场景），其他端只需要支持websocket即可。
~~~

# websocket 协议头定制
~~~
X-Genius-ClientId: userid
X-Genius-UserAgent: Linux/android
X-Genius-DeviceType: outdoor/room/mobile
~~~