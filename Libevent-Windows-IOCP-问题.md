# 问题  
  libevent在 windows 平台默认使用 select，如果处理大量连接，会有严重的性能问题。libevent支持IOCP，可以使得性能有显著提升。  
# 开启 IOCP  
~~~
    evthread_use_windows_threads();//这句话是必须的，否则会有问题
 
    struct event_config* cfg = event_config_new();
    event_config_set_flag(cfg,EVENT_BASE_FLAG_STARTUP_IOCP);
    SYSTEM_INFO si;
    GetSystemInfo(&si); //使用系统真实的核心数即可
    event_config_set_num_cpus_hint(cfg,si.dwNumberOfProcessors); 
    event_base *base = event_base_new_with_config(cfg); 
    event_config_free(cfg);
~~~  

# 当我们作为TCP 服务器的时候  
  如果我们开发的是TCP服务器，那么一切都可以正常运行，比如 
  1. 通过侦听到的 fd 创建 bufferevent 对象。  
  2. bufferevent_setcb()...   
  3. buffent_enable(,EV_READ | EV_WRITE).   
  
  一般，我们要处理 OnEvent callback:  
~~~
  void OnEvent(struct bufferevent* bev,short error, void* ctx){  
    if(error & BEV_EVENT_EOF){  
      //连接正常结束
    }else if(error & (BEV_EVENT_EOF | BEV_EVENT_ERROR){ 
      int os_err = EVUTIL_SOCKET_ERROR ();
      //连接关闭，我们可以获得错误码
    }
  }
~~~

# 当我们当作客户端使用的时候，问题就出现了  
  前面正常进行。 但是  
~~~
  void OnEvent(struct bufferevent* bev,short error, void* ctx){  
    if(error & BEV_EVENT_EOF){  
      //连接正常结束
    }else if(error & (BEV_EVENT_EOF | BEV_EVENT_ERROR){ 
      int os_err = EVUTIL_SOCKET_ERROR ();
      //当调用bufferevent_socket_connect或者bufferevent_socket_connect_hostname 之后  
      //我们先得到了一个 BEV_EVENT_ERROR,且 os_err==0 
      //此刻应该忽略此错误，否则连接将被关闭。  
      //通过跟踪，似乎是Windows ConnectEx 发生了 10057错误，这个错误被捕获，并且在libevent 产生回调的时候清除了此错误  
      //但是回调依然在进行。
    }else if (error & BEV_EVENT_CONNECTED){
      //connect success!!!
    }
  }
~~~
 上述情况，一般可以通过忽略 os_err=0的情况，但作为服务器的时候不能忽略。否则连接将不能及时关闭。  