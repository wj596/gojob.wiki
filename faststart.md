# 快速开始



1、下载安装包 ，并解压

2、在MySQL上新建一个名称为：gojob 的数据库

3、修改 'application.yml',中的数据库连接

```
# HTTP服务端口
http_server_port: 8071 
# 签名秘钥，用于api接口验签、调度接口验签、集群节点通信验签
sign_secret_key: gojob 
datasource: # 数据源配置
  -
    driver_name: mysql #数据库驱动名称
    data_source_name: 你的数据库用户名:你的数据库密码@tcp(127.0.0.1:3306)/gojob?parseTime=true  #数据源名称
logger:
  level: info
```

4、双击 'gojob.exe', 即可看到启动界面

<img src="https://github.com/wj596/shares/blob/master/gojob/gojob10.png">

5、浏览器访问 ‘ http://localhost:8071/ ’  ，使用初始的用户名admin 密码 123456   即可进入系统。 别忘了修改您的密码

7、点击菜单栏 "任务管理"  点击 "添加"按钮，建立一个测试任务

 任务名称 填写： 测试任务

 Cron表达式  填写：*/5 * * * * ?

 任务执行方法  填写：/ping

 执行节点选择策略  选择：随机

 节点地址  填写：127.0.0.1:8071

点击"提交" 即可，如下图：

<img src="https://github.com/wj596/shares/blob/master/gojob/gojob11.png">

任务建立完成，任务列表，如下图：

<img src="https://github.com/wj596/shares/blob/master/gojob/gojob12.png">

8、点击菜单栏 "调度日志"  可以看到该任务的执行日志，如下图：

<img src="https://github.com/wj596/shares/blob/master/gojob/gojob13.png">
