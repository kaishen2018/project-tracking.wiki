## ActiveMQ
- [Docker 官方](https://hub.docker.com/r/rmohr/activemq)
```
# port list
61616 JMS
8161  UI
5672  AMQP  (since `rmohr/activemq:5.12.1`)
61613 STOMP (since `rmohr/activemq:5.12.1`)
1883  MQTT  (since `rmohr/activemq:5.12.1`)
61614 WS    (since `rmohr/activemq:5.12.1`)
```
```
docker run -p 61616:61616 -p 8161:8161 -p 5672:5672 -p 61613:61613 -p 1883:1883  -p 61614:61614\
           -v /your/persistent/dir/conf:/opt/activemq/conf \
           -v /your/persistent/dir/data:/opt/activemq/data \
           rmohr/activemq
```

查看WEB管理页面：
浏览器输入http://127.0.0.1:8161/，点击Manage ActiveMQ broker使用默认账号/密码：admin/admin进入查看

## kafka
- [KAFKA 测试/开发环境快速构建](https://www.jianshu.com/p/daea2db9cceb)
- [kafka 镜像](https://hub.docker.com/r/landoop/fast-data-dev/)

### 快速启动
```
docker run -d -p 12181:2181 -p 13030:3030 -p 8081-8083:8081-8083 \
           -p 9581-9585:9581-9585 -p 19092:9092 \
           --net kong-net -e USERNAME=admin -e PASSWORD=admin\
           --name kafka-zk-ui landoop/fast-data-dev
```
## WordPress CMS 建站平台
- [参考](https://www.jianshu.com/p/cdd94d6c2d68)
### 安装 MYSQL
```

```
### 安装 WordPress
```

```
