1：在和manage.py同一级创建django_wsgi.py文件

!/usr/bin/env python（前面加一个#)

coding: utf-8（前面加一个#)

import os

import sys

reload(sys)

sys.setdefaultencoding('utf8')

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "mysite.settings")

from django.core.handlers.wsgi import WSGIHandler

application = WSGIHandler()

2：新建django_socket.xml文件

<uwsgi>

    <socket>:8077</socket>

    <chdir>工程路径</chdir>

    <module>django_wsgi</module>

    <processes>4</processes> <!-- 进程数 --> 

    <daemonize>uwsgi.log</daemonize>

</uwsgi>

3：配置nginx

在conf/nginx.conf中配置对应的django的服务

   server{

        listen 8070;

        server_name 127.0.0.1;

        access_log /home/devil/django/wsn/logs/access.log;

        error_log /home/devil/django/wsn/logs/error.log;

        location /{

            include uwsgi_params;

            uwsgi_pass 127.0.0.1:8077;

        }
        location /favicon.ico{

            root /home/devil/django/wsn/WSN/wsn/media/images;

        }

        location /static/{

            root /home/devil/django/wsn/WSN/wsn;

        }

    }

4：需要注意，开启虚拟环境后，使用当前用户启动Django项目，我是用root开启的，所以一直报500错误（页面显示就Internal Server 

Error）。

5：启动Nginx时，可能会报错（error while loading shared libraries: libpcre.so.1: cannot open shared object file: No 
such file or directory），需要执行下面的软链操作：

ln -s /usr/local/lib/libpcre.so.1 /lib64

（OR ln -s /usr/local/lib/libpcre.so.1 /usr/lib/libpcre.so.1）