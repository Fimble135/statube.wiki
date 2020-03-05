# virtualbox上のゲストOSからgitを使用する方法について

なるべく開発環境をLinuxかMacOSで統一したい
ここではVitualbox上のCentOS7から本リポジトリをgit cloneする方法について記述する

### 前提条件
VirtualboxにCentOS7をインストール済み  

### teratermからCentOS7にssh接続する

ゲストOSのIPアドレスを参照
```
$ ifconfig
```

inetをteraterm接続時に入力

### 最新版のgitをダウンロード

**centos gitを最新バージョンに上げる**  
https://qiita.com/r12tkmt/items/d32b288e85611ae8457d  
こちらの記事を参照しCentOS7にgitをダウンロードする

2020/03/05時点でのgitのversion
```
$ git --version
git version 2.22.2
```

### 公開鍵を登録

公開鍵を生成
```
$ ssh-keygen
```

.sshディレクトリ下に秘密鍵`id_rsa`と公開鍵`id_rsa.pub`が生成されるので、公開鍵`id_rsa_pub`の方を  
catコマンドで参照し登録します