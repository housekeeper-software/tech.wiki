~~~
version: '3.1'
services:

  redis:
    image: redis:latest
    container_name: redis
    restart: always 
    privileged: true
    command:
      --requirepass "xxxx"
      --save ""
      --appendonly no
    ports:
      - 6379:6379
    volumes:
      - /usr/local/redis/conf:/etc/redis
      - /usr/local/redis/data:/data
      - /etc/localtime:/etc/localtime   
    environment:
      - "TZ=Asia/Shanghai" 
      - REDIS_AOF_ENABLED=no
~~~