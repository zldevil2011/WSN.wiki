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


   

