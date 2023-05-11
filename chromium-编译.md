# 我们只编译 base库
~~~
75.0.3770.100这个版本之后的版本，md5将转为boringssl,另外，80版本之后，将使用absl作为基础库，
所以，我们选择满足条件的最后一个75版本作为分支.  
https://chromium.googlesource.com/chromium/src/+/75.0.3770.100 


mkdir ~/chromium && cd ~/chromium
fetch --nohooks chromium
git checkout 75.0.3770.100 -b v-75.0.3770.100
gclient sync --with_branch_heads

 gn gen out/Debug --args='target_os="linux"  
 target_cpu="x64"   
 is_debug=true 
 is_clang=false 
 is_official_build=false 
 enable_nacl=false 
 treat_warnings_as_errors=false 
 is_component_build=true 
 use_cups=false   
 use_custom_libcxx=false 
 use_rtti=false 
 use_custom_libcxx_for_host=false 
 use_glib=false 
 use_aura=false 
 use_dbus=false 
 use_gold=true 
 use_goma=false 
 use_lld=false 
 use_udev=false 
 linux_use_bundled_binutils=true 
 use_ozone=true 
 ozone_platform="headless"  
 ozone_auto_platforms=true 
 ozone_platform_x11=false 
 ozone_platform_wayland=false 
 ozone_platform_headless=true'

autoninja -C out/Debug base

~~~