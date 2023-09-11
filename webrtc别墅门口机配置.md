# app.json
~~~
{
   "interface":"eth0", #主网卡接口名称，一般设备上只有一个网卡,ifconfig看下
   "workspace":"/data/webrtc/jingxi", //影子文件目录，此目录必须可写
   "scheme":"webrtc_outdoor", //用于升级定义的命令空间，正式版应该是 linux
   "disableFaceRecognition":false, //是否禁用人脸识别，如果禁用，人脸识别引擎不会启动
   "autoReboot":"2,0-5", //设备自动重启规则，2表示2天重启一次，0-5：表示在0点到5点之间随机找个时间启动，每次都不固定，减少服务器的并发压力  
   "screenOffDelay":60, //灭屏时间，虽然此设备没有屏幕，但需要设置，时间合适，讲关闭摄像头和灯光
   "externalServiceTimeout":300 //外部服务(extservice)定时重启，单位为分钟，一般不需要改
}
~~~

# device.json
~~~
{
   "camera":[
      {
         "camera_id":1,
         "name":"RGB",
         "vi_dev_name":"rkispp_scale0",
         "rotation":90,
         "fps":30,
         "channel_id":0,
         "buf_cnt":2,
         "capture_size":"1280,720",
         "iq_file_dir":"/etc/iqfiles"
      },
      {
         "camera_id":0,
         "name":"IR",
         "vi_dev_name":"rkispp_scale0",
         "rotation":270,
         "fps":30,
         "channel_id":1,
         "buf_cnt":2,
         "capture_size":"1280,720",
         "iq_file_dir":"/etc/iqfiles"
      }
   ],
   "encoder":{
      "coded_size":"480,860",
      "fps":25
   },
   "display":{
      "vo_dev_name":"/dev/dri/card0",
      "display_size":"800,1280"
   },
   "qrcode":{
      "qr_code_interval":500,
      "crop_rect":"0,0,1280,720",
      "target_size":"544,960",
      "authedExpiredTime":120,
      "unAuthedExpiredTime":60,
      "miniRepeatTime":2
   },
   "mp4":{
      "rcMode":"VBR",
      "gop":300,
      "bitrateFactor":3.0,
      "computeBitrate":false
   }
}
~~~