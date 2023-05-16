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
"reason":0 #挂断会话，可以设置原因
}

server:只需要在offer的时候提供，其他命令无需提供。接收方应当使用此地址信息用于webrtc地址协商。 
发起方应当在呼叫时从服务器申请地址，否则存在账号过期的风险
~~~

# CMD枚举
~~~
const char kSDPOffer[] = "offer";  #相当于invite,此刻需要设置server,payload
const char kSDPAnswer[] = "answer"; #对方回复的sdp，此刻有效的是payload
const char kICECandidate[] = "candidate"; #转发ice candidate
const char kPickup[] = "pickup"; #对方摘机，此刻可以使能音频
const char kHangup[] = "hangup"; #对方挂断，我方也需要结束会话
const char kMessage[] = "message"; #传送自定义消息，消息在payload中，可以是任意格式,注意开锁指令等需要使用这个信令
~~~

# statusCode
~~~
enum StatusCode {
 StatusOK = 0,
 StatusPeerOffline
};
~~~

# Reason
~~~
enum Reason {
 ReasonNone,
 ReasonBusy,
 ReasonBadCredentials,
 ReasonNotAnswered,
 ReasonDeclined,
 ReasonTimeout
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

# 开锁
~~~
cmd: message
payload: 
{
 "type":"unlock",
 "data":"",
 "id":"标识本次命令的id",
 "ack":false/true,
 "result":0
}
~~~
# 文本
~~~
cmd:message
payload:
{
 "type":"unlock",
 "data":"",
 "id":"标识本次命令的id",
 "ack":false/true,
 "result":0
}
~~~
# 梯控
~~~
cmd:message
payload:
{
 "type":"elevator",
 "data":"", # '1'=召梯，'2'=授权
 "id":"标识本次命令的id",
 "ack":false/true,
 "result":0
}
~~~

# 备注
~~~
如上所述，cmd=message 的payload格式都是一样的，包含了发起和应答两种场景。具体正文放在data中。
result可能有：
0:成功
1:无授权
2:不支持的命令
3：其他错误
~~~

# 协议传输
~~~
可以有两种方式：
1.通过 websocket，这个需要服务器支持，服务器可以部署在社区里，或者云端，根据场景而定。  
2.通过 udp 点对点发送。双方均需要侦听在 9988端口，发送消息直接往对方这个端口发送，从这个端口接收其他端的消息。 
一般来说，室内机和室外机两种方式同时支持（除非是不支持点对点连接的场景），其他端只需要支持websocket即可。
~~~