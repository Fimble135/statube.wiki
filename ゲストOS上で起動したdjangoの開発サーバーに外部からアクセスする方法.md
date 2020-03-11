ハマりポイント

setting.pyのALLOWED_HOSTSに開発用サーバーのIPアドレスを追記

```
vim settings.py
・・・
ALLOWED_HOSTS = ["IP"]
・・・
```

runserver時に開発用サーバーのIPアドレスを追記

```
$ python manage.py runserver ${開発サーバのIPアドレス}:8080
```

これで通らないときはゲストOS側のfirewallが作動しているかチェック

```
$ systemctl stop firewalld
```

多分これで通る