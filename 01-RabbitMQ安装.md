##### 安装Erlang
* 安装erlang依赖的基本环境
```
yum -y install make gcc gcc-c++  kernel-devel m4 ncurses-devel openssl openssl-devel xmlto
```
* 安装Erlang
```
# 下载安装Erlang：http://www.erlang.org/downloads (otp_src_19.1.tar.gz)
cd /usr/local/service/
tar xvf otp_src_19.1.tar.gz
cd otp_src_19.1
./configure
make
make install
```

##### 安装Python、simplejson
```
yum -y install python
#下载：https://pypi.python.org/pypi/simplejson#downloads
cd /usr/local/service/
tar xvzf simplejson-3.10.0.tar.gz
cd simplejson-3.10.0
python setup.py install
```
##### 安装RabbitMQ
```
#下载：http://www.rabbitmq.com/releases/rabbitmq-server/v3.5.7/
cd /usr/local/service/
tar zxvf 
```
##### RabbitMQ默认参数
* 访问地址：http:127.0.0.1:15672
* 默认端口：5672
* 用户名/密码：guest/guest
