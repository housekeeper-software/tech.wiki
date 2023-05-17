# JSON格式
~~~
{
"cmd":"SDP_OFFER", #表示命令类型
"from":"1",  #发送者的id
"to":"2", #接收者的id
"sessionId":"1212", #本次会话标识
"payload":"", #根据cmd不同，意义也不同，可以是sdp,ice,message... ，这里是base64 编码
"iceServerList":"", #一定表示ice server list 字符串 , 这里是base64编码
"userAgent":"android/version;room/version 或者 mobile/version 或者 outdoor/version", #这里的room/version，表示室内机，mobile/version表示移动端，outdoor/version表示室外机,后面的版本表示产品版本。  
"timestamp":"2023-05-17T05:52:01.123Z", #消息发送时间,ISO8601 format
"statusResponse":{
 "statusCode":"200",200表示转发成功，404表示没有找到这个id,或者对方不在线,400表示请求参数错误
 "description":"peer offline"
}
}

iceServerList:只需要在offer的时候提供，其他命令无需提供。接收方应当使用此地址信息用于webrtc地址协商。 
发起方应当在呼叫时从服务器申请地址，否则存在账号过期的风险 
如果服务器无法将消息提交给对方，则返回错误，from："server"，
~~~

# CMD枚举
~~~
const char kSDPOffer[] = "SDP_OFFER";  #相当于invite,此刻需要设置server,payload
const char kSDPAnswer[] = "SDP_ANSWER"; #对方回复的sdp，此刻有效的是payload
const char kICECandidate[] = "ICE_CANDIDATE"; #转发ice candidate
const char kStatusReponse[]= "STATUS_RESPONSE";表示服务器的状态回复，只有当失败的时候才会回复
const char kGoAway[]="GO_AWAY"; 表示直接结束会话，对端无法回复
const char kMessage[] = "MESSAGE"; #传送自定义消息，消息在payload中
~~~


# iceServerList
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
 "result":0 #命令执行结果
}

type 有如下类型：
ping:测试对方是否在线，对方回复 pong
decline:拒绝接受会话请求,可以在 result提供原因
pickup:摘机,无需回复
hangup:挂机 无需回复
unlock:开锁 需要回复 unlock_ack
elevator:梯控，召梯:"data":"1", 授权:"data":"2", 需要回复: evevator_ack
text:文本消息,消息正文需要base64, 可选回复:text_ack
如果上述指令与session无关，则sessionid为空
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
对端收到 offer，但此刻不能接听，比如正在处理其他呼叫。可以通过 cmd=message，发送type:decline，result:ResultBusy
~~~

# 协议传输
~~~
可以有两种方式：
1.通过 websocket，这个需要服务器支持，服务器可以部署在社区里，或者云端，根据场景而定。  
2.通过 http 点对点发送。双方均需要侦听在 18080 端口，发送消息直接往对方这个端口发送，从这个端口接收其他端的消息。
一般来说，室内机和室外机两种方式同时支持（除非是不支持点对点连接的场景），其他端只需要支持websocket即可。
~~~

# websocket 协议头定制
~~~
X-Genius-ClientId: userid
X-Genius-UserAgent: android/version;room/version
~~~