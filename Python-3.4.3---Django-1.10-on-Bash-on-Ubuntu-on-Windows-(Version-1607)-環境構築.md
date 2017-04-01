// デフォルトの python は 2.7.6
yusuke@YOGA710: ~/workspace $ python
Python 2.7.6 (default, Oct 26 2016, 20:30:19)
[GCC 4.8.4] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()

// デフォルトの python3 は 3.4.3
yusuke@YOGA710: ~/workspace $ python3
Python 3.4.3 (default, Nov 17 2016, 01:08:31)
[GCC 4.8.4] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()

// python のデフォルトのバージョンを 2.x から 3.x に変更
yusuke@YOGA710: ~/workspace $ sudo update-alternatives --remove python /usr/bin/python2
yusuke@YOGA710: ~/workspace $ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 1
update-alternatives: using /usr/bin/python3 to provide /usr/bin/python (python) in auto mode
yusuke@YOGA710: ~/workspace $ python
Python 3.4.3 (default, Nov 17 2016, 01:08:31)
[GCC 4.8.4] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()

// pip をインストール
yusuke@YOGA710: ~/workspace $ sudo apt-get install python3-pip
yusuke@YOGA710: ~/workspace $ which pip3
/usr/bin/pip3
yusuke@YOGA710: ~/workspace $ sudo ln -s /usr/bin/pip3 /usr/bin/pip
yusuke@YOGA710: ~/workspace $ which pip
/usr/bin/pip
yusuke@YOGA710: ~/workspace $ pip -V
pip 1.5.4 from /usr/lib/python3/dist-packages (python 3.4)

// virtualenv をインストールし、d110env という名前でディレクトリを作成
yusuke@YOGA710: ~/workspace $ sudo pip install virtualenv
Downloading/unpacking virtualenv
  Downloading virtualenv-15.1.0-py2.py3-none-any.whl (1.8MB): 1.8MB downloaded
Installing collected packages: virtualenv
Successfully installed virtualenv
Cleaning up...
yusuke@YOGA710: ~/workspace $ virtualenv --python=python3 dj110env
Already using interpreter /usr/bin/python3
Using base prefix '/usr'
New python executable in /mnt/c/workspace/dj110env/bin/python3
Also creating executable in /mnt/c/workspace/dj110env/bin/python
Installing setuptools, pip, wheel...done.
yusuke@YOGA710: ~/workspace $ source dj110env/bin/activate
(dj110env) yusuke@YOGA710: ~/workspace $ deactivate

// Django 1.10 をインストール
yusuke@YOGA710: ~/workspace $ source dj110env/bin/activate
(dj110env) yusuke@YOGA710: ~/workspace $ pip -V
pip 9.0.1 from /mnt/c/workspace/dj110env/lib/python3.4/site-packages (python 3.4)
(dj110env) yusuke@YOGA710: ~/workspace $ sudo pip install django==1.10
Downloading/unpacking django==1.10
  Downloading Django-1.10-py2.py3-none-any.whl (6.8MB): 6.8MB downloaded
Installing collected packages: django
Successfully installed django
Cleaning up...
(dj110env) yusuke@YOGA710: ~/workspace $ django-admin --version
1.10

// python コマンドからインストールした Django のバージョンを確認
(dj110env) yusuke@YOGA710: ~/workspace $ sudo python
Python 3.4.3 (default, Nov 17 2016, 01:08:31)
[GCC 4.8.4] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import django
>>> print(django.get_version())
1.10

// もしくは
(dj110env) yusuke@YOGA710: ~/workspace $ sudo python -m django --version
1.10

ここから、以下のチュートリアルをやってみる

はじめての Django アプリ作成、その 1 | Django documentation | Django
https://docs.djangoproject.com/ja/1.10/intro/tutorial01/

// バージョンを確認し、mysite プロジェクトを作成
(dj110env) yusuke@YOGA710: ~/workspace $ sudo python -m django --version
1.10
(dj110env) yusuke@YOGA710: ~/workspace $ django-admin startproject mysite

// 1つめの mysite に移動
(dj110env) yusuke@YOGA710: ~/workspace $ cd mysite/

// git 管理を開始
($ git config --global user.name "Yusuke Dev"
($ git config --global user.email "ysk.kns.dev@gmail.com"
($ git config --global color.ui true

(dj110env) yusuke@YOGA710: ~/workspace/mysite $ git init

// GitHub でリポジトリを作成し、リモートリポジトリとして登録し、push まで
yusuke@YOGA710: ~/workspace $ source dj110env/bin/activate
(dj110env) yusuke@YOGA710: ~/workspace/mysite (master) $ git add -A
(dj110env) yusuke@YOGA710: ~/workspace/mysite (master) $ git commit -m "django-admin startproject mysite"
(dj110env) yusuke@YOGA710: ~/workspace/mysite (master) $ git remote add origin git@github.com:yusuke-konishi/dj110onBoW.git
(dj110env) yusuke@YOGA710: ~/workspace/mysite (master) $ git push origin master

https://github.com/yusuke-konishi/dj110onBoW

(dj110env) yusuke@YOGA710: ~/workspace/mysite (master) $ sudo python manage.py runserver
[sudo] password for yusuke:
Performing system checks...

System check identified no issues (0 silenced).

You have 13 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

March 31, 2017 - 15:47:12
Django version 1.10, using settings 'mysite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
[31/Mar/2017 15:47:19] "GET / HTTP/1.1" 200 1767
Not Found: /favicon.ico
[31/Mar/2017 15:47:19] "GET /favicon.ico HTTP/1.1" 404 1936
