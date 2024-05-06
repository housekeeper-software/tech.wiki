# 程序文件
~~~
stale_app：可执行程序
libwebrtc.so: webrtc库
test.json：测试配置
res/resource/sound：一些音效文件
~~~
# 模拟室外机
~~~
此场景完全模拟室外机工作机制，视频是单向的，只发不收，在没有使能ICE的情况下，pjsip,portsip 收不到视频，linphone可以
如果使能ICE，pjsip应该可以，portsip忘记了
./stale_app -intercom，进入 室外机呼叫模式，程序运行之后，支持两个命令行：
./stale_app --cmd=start,启动外呼
./stale_app --cmd=stop, 结束外呼，外呼结束也会自动结束。一般不需要执行stop

在外呼过程中，有几种语音提示：
正在呼叫室内机。。。表示正在呼叫室内机
正在呼叫手机APP，表示正在呼叫移动端app，但是我们目前没有推送，此刻可以用linphone直接模拟器即可成功
正在呼叫业主电话，表示正在打电话
test.json，模拟一个室内房间的所有场景，可以配置多个分机，每个分机可以配置多个路由。
可以通过调整 test.json，验证各项功能
~~~
# 手工测试呼叫和接收，双向视频
~~~
./stale_app，不需参数
默认，stale_app进入接收状态，可以接收外面的呼叫。
./stale_app --cmd=callto#[路由],[账号]，即可执行呼叫执行设备的工作。
其中路由在 test.json中配置的。
账号：如果是p2p，要写成完整账号，，其他的路由不需要，下面是完整的几种情况的例子：
--cmd=callto#p2p,sip:111@192.168.180.11:5060  呼叫点对点的局域网设备，
--cmd=callto@server,svr12121212  呼叫server路由的账号，只需要指定user id即可
--cmd=callto@telephone,18910522333  表示通过 telephone 呼叫手机号
~~~
# DTMF
~~~
按下 #或者*号有语音提示
~~~
# 测试账号
~~~
路由 server 的账号从 别墅门口机测试服务器的数据库中去找一些，最好从后往前找，前面的可能被我用了。
本机 p2p账号，sip:test.json配置@本机ip:端口在test.json中配置
~~~
