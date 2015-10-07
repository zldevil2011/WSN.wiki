1：Ubuntu依赖包：aptitude install python-dev（不安装会报错plugins/python/uwsgi_python.h:2:20: fatal error: Python.h: No such file or directory）

2：export LDFLAGS="-Xlinker --no-as-needed"（这句没有经过验证是否必须）

3：pip install uwsgi
