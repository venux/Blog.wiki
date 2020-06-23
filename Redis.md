# 安装

## 安装gcc

`yum -y install gcc automake autoconf libtool make`

## 安装Redis

`wget http://download.redis.io/releases/redis-6.0.5.tar.gz`

`tar xzf redis-6.0.5.tar.gz`

`cd redis-6.0.5`

`make`

# 启动

`redis-server`

`redis-cli -h IP地址 -p 端口` //默认IP本机 端口6379


