### 内网穿透frp
- [frp 穿透教程](https://diannaobos.com/category-7.html)
- [frp 源码](https://github.com/fatedier/frp)

###  centos 7 安装
#### 1. 下载最新安装包
```
wget https://github.com/fatedier/frp/releases/download/v0.24.1/frp_0.24.1_linux_amd64.tar.gz
```
#### 2 服务配置
```
# 解压
   cd /opt/
   mkdir frp
   cd frp/
   tar -xvf ~/frp_0.24.1_linux_amd64.tar.gz ./

# 配置服务器文件,需要在服务器端进行  
  cat frps.ini 

# 配置客户端配置文件,需要在客户机器端进行
  cat frps.ini 

```

- 配置服务器端面 service 文件 ‘/usr/lib/systemd/system/frps.service ’
```
[Unit]
Description= frp service for proxy your local ip to public 
After=network.target
   
[Service]  
Type=simple  
ExecStart=/opt/frp/frp_0.24.1_linux_amd64/frps -c /opt/frp/frp_0.24.1_linux_amd64/frps.ini
ExecReload=
ExecStop=
PrivateTmp=true  
   
[Install]  
WantedBy=multi-user.target  
```

- 配置客户端 service 文件 ‘/usr/lib/systemd/system/frpc.service ’
```
[Unit]  
Description= frp service for proxy your local ip to public 
After=network.target
   
[Service]  
Type=simple  
ExecStart=/opt/frp/frp_0.24.1_linux_amd64/frpc -c /opt/frp/frp_0.24.1_linux_amd64/frpc.ini
ExecReload=
ExecStop=
PrivateTmp=true  
   
[Install]  
WantedBy=multi-user.target  
```


## 配置新的服务地址
- 目前服务器上增加 服务器地址+自定义域名
- 在 KONG 上配置指定的 service/router
- 配置DNS域名解析
