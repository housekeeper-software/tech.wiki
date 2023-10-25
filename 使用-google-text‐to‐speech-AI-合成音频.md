# 用到网址：
~~~
https://cloud.google.com/text-to-speech?hl=zh-CN
https://www.ipvoid.com/base64-to-mp3/
参考网址:https://dev.to/shittu_olumide_/how-to-save-google-cloud-text-to-speech-199i
~~~

# 合成音频
~~~
1.打开 https://cloud.google.com/text-to-speech?hl=zh-CN,可能需要梯子
2.选择普通话(中国大陆)
3.VoiceTyp: WaveNet
4.选择第一个女声 
5. audio device profile: Small home speaker
6. 可以调整语速，稍快点可以选择 1.07,Pitch：0.80(支持逗号间断)
7. 右键打开 "检查", 在右侧选择网络，录制
8. 输入文本，点击speech
9. 播放完成之后，在右侧找 proxy?开头的日志，复制"audioContent"后面的base64
10. https://www.ipvoid.com/base64-to-mp3/，复制进去下载mp3接口
~~~