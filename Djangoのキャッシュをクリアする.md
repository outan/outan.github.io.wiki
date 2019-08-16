https://www.monotalk.xyz/blog/django-crontab-に-cache-の-削除タスクと削除後のcache作成タスクを仕込む/

```
 [outan@RAndD03:~/workspace/kasumi/django]$ python manage.py shell
Traceback (most recent call last):
  File "manage.py", line 8, in <module>
    from django.core.management import execute_from_command_line
ModuleNotFoundError: No module named 'django'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "manage.py", line 14, in <module>
    ) from exc
ImportError: Couldn't import Django. Are you sure it's installed and available on your PYTHONPATH environment variable? Did you forget to activate a virtual environment?
```

https://stackoverflow.com/questions/47880626/django-manage-py-runserver-invalid-syntax?rq=1
```
(base) [outan@RAndD03:~/workspace/kasumi/django]$ python manage.py runserver
Traceback (most recent call last):
  File "manage.py", line 8, in <module>
    from django.core.management import execute_from_command_line
ModuleNotFoundError: No module named 'django'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "manage.py", line 14, in <module>
    ) from exc
ImportError: Couldn't import Django. Are you sure it's installed and available on your PYTHONPATH environment variable? Did you forget to activate a virtual environment?
```


# Dockerコンテナ上で python manage.py を実行する方法
## docker ps で CONTAINER ID を確認する

```
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                         PORTS                                      NAMES
f606bbfcd27a        kasumi_nginx        "nginx -g 'daemon of…"   About an hour ago   Up About an hour (unhealthy)   0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   kasumi_nginx
d43050a7d279        kasumi_web          "bash -c 'sleep 3; p…"   About an hour ago   Up About an hour (unhealthy)   8000/tcp                                   kasumi_web_1
95f02e2e095f        bdc0d72e2afe        "/bin/sh"                10 days ago         Up 10 days                                                                pycharm_helpers_PY-182.4323.49
```

## CONTAINER ID を指定して dokcer exec を実行する

```
docker exec -it d43050a7d279 python manage.py <command>
```

同様に docker-compose でも実行することができる
```
docker-compose run web python manage.py <command>
```


```
docker-compose run web python manage.py
DATABASES: {'default': {'NAME': 'kasumi_db', 'USER': 'kasumi_user', 'PASSWORD': 'password', 'HOST': 'kasumi-dev-db.cw1ibrag2rfy.ap-northeast-1.rds.amazonaws.com', 'PORT': 3306, 'ENGINE': 'django.db.backends.mysql'}}

Type 'manage.py help <subcommand>' for help on a specific subcommand.

Available subcommands:

[auth]
    changepassword
    createsuperuser

[contenttypes]
    remove_stale_contenttypes

[django]
    check
    compilemessages
    createcachetable
    dbshell
    diffsettings
    dumpdata
    flush
    inspectdb
    loaddata
    makemessages
    makemigrations
    migrate
    sendtestemail
    shell
    showmigrations
    sqlflush
    sqlmigrate
    sqlsequencereset
    squashmigrations
    startapp
    startproject
    test
    testserver

[sectionviewer]
    get_imagefile_from_s3

[sessions]
    clearsessions

[staticfiles]
    collectstatic
    findstatic
    runserver
```

```
outan@RAndD03:~/workspace/kasumi/django]$ docker-compose run web python manage.py shell
DATABASES: {'default': {'NAME': 'kasumi_db', 'USER': 'kasumi_user', 'PASSWORD': 'password', 'HOST': 'kasumi-dev-db.cw1ibrag2rfy.ap-northeast-1.rds.amazonaws.com', 'PORT': 3306, 'ENGINE': 'django.db.backends.mysql'}}
Python 3.7.3 (default, Jun 11 2019, 01:05:09)
[GCC 6.3.0 20170516] on linux
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from django.core.cache import cache
>>> cache.clear()
>>>
```
どんなキャッシュをクリアしたのかはよくわからない。

https://narito.ninja/blog/detail/75/
