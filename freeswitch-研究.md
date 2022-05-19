# 启动镜像
~~~
docker run -it --name=voip --net=host --restart=always -v /data/freeswitch:/etc/freeswitch registry.cn-shanghai.aliyuncs.com/smartlife-docker/freeswitch_voip:1.0 /bin/bash -c "freeswitch -nf"
~~~

