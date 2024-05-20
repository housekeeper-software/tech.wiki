# 目的
只是方便测试，添加删除kamailio用户
# 接口
## 添加账户
~~~
/api/v1/add?domain=?&username=?&password
method: GET
~~~
## 查询账户
~~~
/api/v1/get?username=?
method: GET
~~~

## 删除账户 
~~~
/api/v1/delete?username=?
method: GET
~~~

## 返回所有账号
~~~
/api/v1/getAll
method: GET
~~~

## 批量添加账户
~~~
/api/v1/addM?domain=?&prefix=?&password=?&start=?&count=?
method: GET
举例： /api/v1/addM?domain=1.2.3.4&prefix=zxm&password=123456&start=0001&count=10
~~~

## 批量查询
~~~
/api/v1/getM?&prefix=?
method: GET
~~~

## 批量删除
~~~
/api/v1/deleteM?&prefix=?
method: GET
~~~