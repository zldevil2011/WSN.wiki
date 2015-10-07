1：在和manage.py同一级创建django_wsgi.py文件

#!/usr/bin/env python

# coding: utf-8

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


ln -s /usr/local/lib/libpcre.so.1 /lib64