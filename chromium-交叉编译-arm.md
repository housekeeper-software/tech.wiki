# 基本操作
https://www.cnblogs.com/xl2432/p/11582875.html

# arm交叉编译
~~~


export CC=/opt/qt-5.9.4-arm/host/bin/arm-linux-gnueabi-gcc \
CXX=/opt/qt-5.9.4-arm/host/bin/arm-linux-gnueabi-g++ \
AR=/opt/qt-5.9.4-arm/host/bin/arm-linux-gnueabi-ar \
NM=/opt/qt-5.9.4-arm/host/bin/arm-linux-gnueabi-nm


autoninja -C out/target net  #only compile base,net

gn gen out/target --args='target_cpu="arm" target_sysroot="/opt/qt-5.9.4-arm/host/arm-buildroot-linux-gnueabihf/sysroot"'
~~~

# 参考
~~~
https://joydig.com/port-chromium-to-embedded-linux/
https://codezjx.com/posts/build-chromium-for-android/
https://www.xiaohuait.com/?p=3943
~~~