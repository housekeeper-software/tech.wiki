
./ffmpeg -re -stream_loop -1 -i 1.mp4 -map 0 -c:a copy -c:s copy -vf scale=640:360 -an -vcodec libx264 -b:v 720k -preset ultrafast -tune zerolatency -g 30 -f rtsp -rtsp_transport udp rtsp://192.168.180.5/screenlive


