# 需要安装的组件  
~~~
1. docker and docker-compose  
2. nginx  
3. mysql 5.7.34  
4. opensips:2.4  
5. mediaproxy-relay  
6. transitservice:latest  
~~~
# 规划
~~~
nginx 80 to localhost:9989,如下：  

server {
		listen     80;
		server_name 192.168.180.3;
		location / {
			proxy_pass http://localhost:9989;
			proxy_set_header Host $http_host; 
			proxy_set_header X-Forward-For $remote_addr;
		}
	}
~~~
# 获取部署脚本  
找我
# 可能遇到的问题 
[这里](https://github.com/housekeeper-software/tech/wiki/%E9%80%9A%E8%BF%87%E9%95%9C%E5%83%8F%E9%83%A8%E7%BD%B2-opensips)

# 部署sip注册服务  
脚本：找我  
[详情](https://github.com/housekeeper-software/tech/wiki/%E4%B8%8E%E5%AE%A4%E5%86%85%E6%9C%BA%E6%9C%89%E5%85%B3%E7%9A%84%E4%B8%80%E7%BB%84%E6%8E%A5%E5%8F%A3%E6%9C%8D%E5%8A%A1)
