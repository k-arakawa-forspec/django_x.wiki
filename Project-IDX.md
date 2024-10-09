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

## Django db migrate

Terminal ( Ctrl + ` ) を立ち上げて migrate を実行。

```
python manage.py migrate
```

ここまでスムーズにできていれば以上。
