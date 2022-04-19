# 参考
https://blog.51cto.com/u_15047485/4000240

# 注意
static char bit_string[MAX_PRINT_STRING_LEN];
这个地方并不需要修改

# 需要修改的地方：
~~~
找到./srs/trunk/auto/depends.sh
搜索yum替换为apt
搜索gcc-c++替换为g++
~~~

# DONE