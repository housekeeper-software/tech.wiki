# 从文件中推流
~~~
./ffmpeg -re -stream_loop -1 -i 1.mp4 -map 0 -c:a copy -c:s copy -vf scale=640:360 -an -vcodec libx264 -b:v 720k -preset:v ultrafast -tune:v zerolatency -g 30 -f flv -y rtmp://192.168.180.67/live/livestream
~~~

# 从rtsp拉流并推流
~~~
./ffmpeg -i rtsp://username@password:xxx.xx.xx.xx:port/ -map 0 -c:a copy -c:s copy -vf scale=640:360 -an -vcodec libx264 -b:v 720k -preset:v ultrafast -tune:v zerolatency -g 30 -f flv -y rtmp://192.168.180.67/live/livestream
这里假设 rtsp流是 h265，我们转为h264然后推流
-g 30，表示30帧输出一个关键帧，这样可能有效的降低观看端延迟
~~~


