statubeの開発環境構築手順

## 基本環境
python3.6

別バージョンのpythonになっている方はpyenvで3.6に合わせてください

```
$ python -V
Python 3.6.0
```

### 仮想環境作成

```
$ python3 -m venv myvenv
```

### 実行

```
$ source myvenv/bin/activate
```

### Djangoをインストール
本リポジトリではDjango version 3.0.3を採用します。

```
$ pip3 install django
```

## プロジェクトを作成

```
django-admin startproject first
```

## 開発サーバーを起動

```
$ python3 manage.py runserver

Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 17 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

February 20, 2020 - 13:57:43
Django version 3.0.3, using settings 'first.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```







