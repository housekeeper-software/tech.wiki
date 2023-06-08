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
 "statusCode": 200，表示转发成功，404 表示没有找到这个id,或者对方不在线,400表示请求参数错误
 "description":"peer offline"
}
}

iceServerList:只需要在offer的时候提供，其他命令无需提供。接收方应当使用此地址信息用于webrtc地址协商。 
发起方应当在呼叫时从服务器申请地址，否则存在账号过期的风险 
userAgent是对接收方使用的，服务器并不关心
客户端无需设置： statusResponse，这是服务器回复发送端才使用
enum StatusCode {
 StatusOK = 200, 如果转发成功，服务器一定会回复200
 StatusBadRequest = 400, //表示请求的参数异常
 StatusForbidden = 403, //表示禁止访问
 StatusNotFound = 404, //表示to指向的用户不在线
 StatusMethodNotAllowed = 405, //cmd：不规范
};
~~~

# CMD枚举
~~~
const char kSDPOffer[] = "SDP_OFFER";  #此刻需要设置iceServerList,payload
const char kSDPAnswer[] = "SDP_ANSWER"; #对方回复的sdp，此刻有效的是payload
const char kICECandidate[] = "ICE_CANDIDATE"; #转发ice candidate
以上三个指令是用于webrtc交换信令
const char kMessage[] = "MESSAGE"; #传送自定义消息，消息在payload中
这个表示扩展的自定义消息，用于实现非webrtc的消息传递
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

urls一般是这样的格式： stun:ip:port，或者stun:host:port，表示stun服务器
如果是turn服务器：turn:ip:port,或者 turn:host:port,turn服务器一般设置username和password，而stun一般不用设置
~~~
# 消息命令的payload格式约定
~~~
cmd: message
payload: 
{
 "type":"消息类型",
 "encode":true, #data是否base64编码
 "data":"", #消息正文
 "ack":true
 "result":0 #命令执行结果
}

type 有如下类型：
invite: 在发送offer之前，需要发送invite给对方，可以在data中放置一张快照，base64编码
pickup:摘机,需要回复，但收到摘机指令之后，需要通知其他响应端hangup,result：ResultPickupOtherDevice
hangup:挂机 需要回复
unlock:开锁 需要回复
elevator:梯控，召梯:"data":"1", 授权:"data":"2", 需要回复
text:文本消息,消息正文需要base64, 可选回复
如果上述指令与session无关，则sessionid为空
~~~

# result可能取值
~~~
enum Result {
 ResultNone, #没有错误
 ResultDecline,#直接拒绝，呼叫过程将中止
 ResultBusy, #对方忙碌，无法接收，呼叫过程将继续执行
 ResultBadCredentials, #非法授权
 ResultNotExist #session 不存在
 ResultPickupOtherDevice, #在其他设备上接听，可以在 data中给出具体哪个设备接听
};
~~~

# 协议传输
~~~
可以有两种方式：
1.通过 websocket，这个需要服务器支持，服务器可以部署在社区里，或者云端，根据场景而定。  
2.通过 http 点对点发送。双方均需要侦听在 18080 端口，发送消息直接往对方这个端口发送，从这个端口接收其他端的消息。
  如果是别墅方案，这个端口通过ssdp协议约定，如果是普通方案，需要强制约定。 接口定义为： /api/webrtc
一般来说，室内机和室外机两种方式同时支持（除非是不支持点对点连接的场景），其他端只需要支持websocket即可。
~~~

# websocket 协议头定制
~~~
X-Genius-ClientId: userid
X-Genius-UserAgent=android/version;room/version
X-Genius-Key:xxxx
X-Genius-Nonce=16位随机数
X-Genius-Timestamp=2018-01-29T04:43:02.999Z
X-Genius-Signature=, 将所有key（除了Signature,ClientId)按照字典序排序，最后在拼接成 key=value&key=value,算法： hexencode(HMAC-SHA256(message))

key,secret需要通过其他途径获得

~~~

# 发起会话流程
~~~
1.发起方先方式  cmd:message, type:invite 
2.接收方根据情况回复，ack=true,result：ResultNone 表示同意，其他则表示拒绝，同时表示原因。 
3.在如下情况需要拒绝：
  a) 当前会话已经接通
  b) 已经接通了这个用户的会话，可能在多个通道收到同一个sessionid表示的请求。
  c) 其他
~~~

# 特别注意
我们不使用webrtc数据通道传输指令，因为有些指令并不依赖webrtc通话