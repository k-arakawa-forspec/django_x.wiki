# 背景
[Replit](https://replit.com/pricing) がいつの間にか Starter（Free）プランに  
1200 minutes/month の Development Time 制限を課していた（2024年8月あたり？）。  
圧倒的不足というわけではないがブラウザ開きっぱだけでも消費する場合は枯渇する可能性が。

※筆者は "You've used up all your Development time"

![replit_developtime_over](https://github.com/user-attachments/assets/2ed30569-cfbc-438b-a451-17f2be14c81b)

というわけでお引越しを検討。

# Project IDX とは
https://idx.dev/

Google製のクラウドベースIDE。  
2024年5月（オープンベータ）～ 

## ワークスペース数
https://developers.google.com/idx/guides/troubleshooting?hl=ja#workspace-limits

>IDX のワークスペースは 1 ユーザーにつき 1 つに制限されています。すでに [Google デベロッパー プロフィール](https://developers.google.com/profile/help/overview?hl=ja) 最大 5 つのワークスペースを作成できますGoogle デベロッパー プロフィールを直接作成するには ワークスペースの上限に達したら、[設定を完了] をクリックします。 テンプレート ダッシュボードの通知から選択できます。

# Project IDX での構築

## 前提
[GitHubでのフォーク](https://github.com/k-arakawa-forspec/django_x/wiki/%E7%AC%AC1%E5%9B%9E%EF%BC%882024%E5%B9%B46%E6%9C%88%E5%BA%A6%EF%BC%89%E7%A0%94%E4%BF%AE#github-fork) までは完了している前提。

## アカウント登録
Googleアカウントにログイン済ならスムーズに進んだはず・・・。

## GitHubからのインポート（clone）

![projectidx_home](https://github.com/user-attachments/assets/dc2a6b85-9400-4d5a-9266-0ab43d35c4a9)

"Import a repo" から。  
GitHub上のリポジトリのURLを指定。  
（例）https://github.com/[account_name]/django_x

IDEっぽいレイアウト、というよりVSCodeライクなレイアウトが描画されるまでしばらくかかる。

![projectidx_workspace](https://github.com/user-attachments/assets/6be76af7-20d4-42fa-a28d-1108a518cce3)

## もしプレビューウィンドウにログインフォームではなくエラーメッセージなどが出力される場合
importしたときのmainブランチの状態によってはProject IDX用の設定が含まれていない可能性があり  
WEBアプリの起動に至らない場合がある。  
その場合は

1. 下記2つのファイルを作成する。

- https://github.com/k-arakawa-forspec/django_x/blob/feature/project_idx/.idx/dev.nix
- https://github.com/k-arakawa-forspec/django_x/blob/feature/project_idx/requirements.txt

2. Terminal ( Ctrl + ` ) を立ち上げて下記コマンドを実行。
```shell
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Django db migrate

Terminal ( Ctrl + ` ) を立ち上げて migrate を実行。

```shell
python manage.py migrate
```

## サーバログ
OUTPUT Viewで右上のプルダウンから "IDX" を選択するとサーバログっぽいものが表示される？  
ところどころ "Error" と出力されているのが気になるが・・・。

![output](https://github.com/user-attachments/assets/6feeb867-d2e8-4e04-bffe-d1c97fd801f0)

## Terminal の注意点
Termianl が正常に動作する条件は ↓ のように一番左に `(.venv)` が出力されている状態。

```shell
(.venv) djangox-3749302:~/django_x{main}$ 
```

しばらく放置した後に再読み込みした場合などで ↓ のように `(.venv)` が出力されていない状態になることがある。  
この場合 python manage コマンドなど一部正常に動作しなくなる。

```shell
djangox-3749302:~/django_x{main}$ 
djangox-3749302:~/django_x{main}$ python manage.py
Traceback (most recent call last):
  File "/home/user/django_x/manage.py", line 11, in main
    from django.core.management import execute_from_command_line
ModuleNotFoundError: No module named 'django'
...
```

こうなった場合は ↓ のコマンドを実行。

```shell
source /home/user/django_x/.venv/bin/activate
```

`(.venv)` が出力されている状態 ↓ になる。

```shell
(.venv) djangox-3749302:~/django_x{main}$ 
(.venv) djangox-3749302:~/django_x{main}$ python manage.py 
```


## 以上
ここまでスムーズにできていれば以上。
