# DEVOPS 自动化部署运维平台
## 目录
- Docker 基础
- Grafana 基础
- ELK 基础

## Docker 基础
### 基本概念
- 虚拟化技术
- docker & k8s
- 镜像 & 容器
### 环境准备
- CentOS 7 安装 docker
```
# 参考： https://www.cnblogs.com/yufeng218/p/8370670.html
wget https://download.docker.com/linux/centos/7/x86_64/stable/Packages/docker-ce-18.06.0.ce-3.el7.x86_64.rpm 
yum-config-manager     --add-repo     https://download.docker.com/linux/centos/docker-ce.repo
yum list docker-ce --showduplicates | sort -r 
yum install docker-ce-18.03.0.ce 
systemctl status docker 
systemctl start docker 

```

## Grafana 基础

## ELK 基础
### 基础概念
- Filebeat
- Logstash
- ElasticSearch
- Kibana
### 安装
- [ELK 工作原理](https://www.cnblogs.com/aresxin/p/8035137.html)
- ELK 基本安装
  - [手工安装- beat+logstash](http://blog.51cto.com/zero01/2079879)
  - [手工安装- logstash](https://www.cnblogs.com/onetwo/p/6059231.html)
  - [Docker安装](https://www.jianshu.com/p/a40c36beee63)
    - [Docker 官网安装ES](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html)
    - [Docker 官网安装Kibana](https://docs.docker.com/samples/library/kibana/)
#### 

```
# 切换 Docker 国内镜像
curl -sSL https://get.daocloud.io/daotools/set_mirror.sh | sh -s http://ef017c13.m.daocloud.io
# 启动 一个 es 实例
docker run -d  -p 9200:9200 -v /opt/elasticsearch/data:/usr/share/elasticsearch/data --name elasticsearch elasticsearch
```