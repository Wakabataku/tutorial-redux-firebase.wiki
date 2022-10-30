# 下準備
本ページでは，書籍の登録を受け付けたら，そのアカウントに対してメッセージを送信する機能をつくる．

LINE公式アカウントによるアカウントへのメッセージ送信は，少々めんどくさいセキュリティ手順を踏む必要がある．しかも，これは毎月行う必要があるため，アプリの方では，いつか自動化しようと考えている．

具体的な手順は，おなじみ[LINE Developers](https://developers.line.biz/ja/docs/messaging-api/generate-json-web-token/)に記載されているが，ここでは，自分がすでに行っている方法を記述する．



それでは，さっそくfunctions/src/functions/sendMessage.tsを作成する．

