Nginx的安装模块依赖性Nginx需要依赖下面3个包：

1. gzip 模块需要 zlib 库 ( 下载: http://www.zlib.net/ )

2. rewrite 模块需要 pcre 库 ( 下载: http://www.pcre.org/ )

3. ssl 功能需要 openssl 库 ( 下载: http://www.openssl.org/ )

Nginx包下载: http://nginx.org/en/download.html

图解教程

第一步： 下载安装所需包

openssl-fips-2.0.10.tar.gz

zlib-1.2.8.tar.gz

pcre-8.37.tar.gz

nginx-1.8.0.tar.gz

第二步:依次安装openssl-fips-2.0.10.tar.gz/zlib-1.2.8.tar.gz/pcre-8.37.tar.gz/nginx-1.8.0.tar.gz

tar -zxvf openssl-fips-2.0.10.tar.gz

cd openssl-fips-2.0.10

./config 

make

make install

tar -zxvf zlib-1.2.8.tar.gz

cd zlib-1.2.8

./configure 

make

make install

tar -zxvf pcre-8.37.tar.gz

cd pcre-8.37

./configure 

make

make install

tar -zxvf nginx-1.8.0.tar.gz

cd nginx-1.8.0

./configure --with-pcre=../pcre-8.37 --with-zlib=../zlib-1.2.8 --with-openssl=../openssl-fips-2.0.10

make 

make install （在安装过程中可能报错src/core/ngx_regex.h:15:18:fatalerror:pcre.h:Nosuchfileordirectorymakenginx，需要安装apt-get install libpcre3-dev）

第三步：检测是否安装成功

cd  /usr/local/nginx/sbin

./nginx -t

出现如下信息则证明安装成功：

nginx: the configuration file /usr/local/nginx/conf/nginx.conf syntax is ok

nginx: configuration file /usr/local/nginx/conf/nginx.conf test is successful

第四步：启动Nginx

./nginx



