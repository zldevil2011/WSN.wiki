1:安装python

2:安装django
   
   pip install django

3:建立django

   djangp-admin.py startproject wsn

   python manage.py startapp app

4:安装app

   在settings.py INSTALLED_APP 中添加app

5：更改数据库连接

   DATABASES = {

     'default': {

        'ENGINE': 'django.db.backends.mysql',

        'NAME': 'wsn',

        'USER':'root',

        'PASSWORD':'root',

        'HOST':'127.0.0.1',

        'PORT':'3306',

        'OPTIONS':{'charset':'utf8mb4'},

    }

}
6:配置model

   在app/models中写入需要的模型属性，类似于建立数据库表的时候的形式

   在app/admin.py中注册刚刚写的models

7：数据库写入，执行下列操作，将model写入数据库

   python manage.py makemigrations

   python manage.py migrate
 
   python manage.py syncdb(这一步会建立管理员账号，管理Django自带的admin)

8：配置app的urls列表，并添加到wsn下面的urls中

urlpatterns = patterns('',url('^welcome/', views.welcome.welcome, name='welcome')   )

url(r'', include('app.urls')),

9：建立静态文件文件夹和路径配置
   
   settings:  STATIC_PATH = './media'

   url(r'^site_media/(?P<path>.*)$', 'django.views.static.serve', {'document_root': settings.STATIC_PATH})


   

