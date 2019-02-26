# 快速搭建 kafka
- [KAFKA 测试/开发环境快速构建](https://www.jianshu.com/p/daea2db9cceb)
- [kafka 镜像](https://hub.docker.com/r/landoop/fast-data-dev/)

## 快速启动
```
docker run -d -p 12181:2181 -p 13030:3030 -p 8081-8083:8081-8083 \
           -p 9581-9585:9581-9585 -p 19092:9092 \
           --net kong-net -e USERNAME=admin -e PASSWORD=admin\
           --name kafka-zk-ui landoop/fast-data-dev
```