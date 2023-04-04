# webrtc 版本 (m88)
https://webrtc.googlesource.com/src.git/+log/refs/branch-heads/4324

# rv1109 gen 参数
~~~
gn gen out/target --args='target_os="linux" target_cpu="arm" arm_arch="armv7-a" 
 arm_tune="cortex-a7" 
 arm_version=7 
 arm_optionally_use_neon=true 
 arm_fpu="neon-vfpv4" 
 is_clang=false 
 is_debug=false 
 is_nacl_glibc=false 
 libyuv_use_neon=true 
 rtc_build_with_neon=true 
 rtc_include_pulse_audio=false 
 rtc_use_gtk=false 
 strip_debug_info=true 
 treat_warnings_as_errors=false 
 use_aura=false use_dbus=false 
 use_gold=true use_goma=false 
 use_lld=false use_ozone=false 
 use_udev=false 
 rtc_build_examples=false 
 rtc_build_tools=false 
 rtc_include_tests=false 
 rtc_include_builtin_audio_codecs=true
 use_glib=false 
 rtc_use_x11=false 
 arm_float_abi="hard" 
 rtc_use_pipewire=false  
 use_custom_libcxx=false 
 use_custom_libcxx_for_host=false 
 rtc_use_h264=false 
 proprietary_codecs=true 
 rtc_enable_protobuf=false 
 rtc_desktop_capture_supported=false
 use_rtti=true 
 rtc_build_json=true  
 ffmpeg_branding="Chrome"  
 use_openh264=true 
 is_component_build=false 
 rtc_include_internal_audio_device=false 
 use_libjpeg_turbo=false 
  use_system_libjpeg=true 
 target_sysroot="/opt/qt-5.9.4-arm/host/arm-buildroot-linux-gnueabihf/sysroot"'
~~~

# linux gen
~~~
gn gen out/devdebug --args='target_os="linux" 
 target_cpu="x64" 
 is_clang=false 
 is_debug=true 
 is_nacl_glibc=false 
 rtc_use_gtk=false 
 strip_debug_info=true 
 treat_warnings_as_errors=false 
 use_aura=false use_dbus=false 
 use_gold=true use_goma=false 
 use_lld=false use_ozone=false 
 use_udev=false 
 rtc_build_examples=false 
 rtc_build_tools=false 
 rtc_include_tests=false 
 rtc_include_builtin_audio_codecs=true
 use_glib=false 
 rtc_use_x11=false 
 rtc_use_pipewire=false  
 use_custom_libcxx=false 
 use_custom_libcxx_for_host=false 
 rtc_use_h264=false 
 proprietary_codecs=true 
 rtc_enable_protobuf=false 
 rtc_desktop_capture_supported=false
 use_rtti=true 
 rtc_build_json=true  
 ffmpeg_branding="Chrome"  
 use_openh264=true 
 is_component_build=false 
 rtc_enable_avx2=false 
 rtc_include_internal_audio_device=false'
~~~