# 从文件中推流
~~~
./ffmpeg -re -stream_loop -1 -i 1.mp4 -map 0 -c:a copy -c:s copy -vf scale=640:360 -an -vcodec libx264 -b:v 720k -preset:v ultrafast -tune:v zerolatency -g 30 -f flv -y rtmp://192.168.180.67/live/livestream
~~~

# 从rtsp拉流转码推流
~~~
./ffmpeg -i rtsp://username@password:xxx.xx.xx.xx:port/ -map 0 -c:a copy -c:s copy -vf scale=640:360 -an -vcodec libx264 -b:v 720k -preset:v ultrafast -tune:v zerolatency -g 30 -f flv -y rtmp://192.168.180.67/live/livestream
这里假设 rtsp流是 h265，我们转为h264然后推流
-g 30，表示30帧输出一个关键帧，这样可能有效的降低观看端延迟
此种方式比较耗费CPU资源，包含265解码，h264编码，所以，网关最好有GPU
~~~

# 从rtsp拉流直接推流
~~~
./ffmpeg -i rtsp://admin:ssc82893388@192.168.180.200:554/Streaming/Channels/102 -vcodec copy -acodec copy -f flv -y rtmp://192.168.180.67/live/livestream
如果摄像头输出h264，可以直接推流，无需转码，此种方式CPU占用很低，因为只是收包再打包而已。
~~~

# SRS 配置
~~~
如果我们前端选择webrtc，./objs/srs -c rtmp2rtc.conf
candidate $CANDIDATE;默认为本机ip

推流端用 ffmpeg， 推rtmp流到srs，srs转换为webrtc
~~~

