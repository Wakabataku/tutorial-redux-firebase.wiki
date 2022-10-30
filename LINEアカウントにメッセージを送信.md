# 下準備
本ページでは，書籍の登録を受け付けたら，そのアカウントに対してメッセージを送信する機能をつくる．

LINE公式アカウントによるアカウントへのメッセージ送信は，少々めんどくさいセキュリティ手順（公開鍵の登録など）を踏む必要がある．しかも，これは毎月行う必要があるため，アプリの方では，いつか自動化しようと考えている．

具体的な手順は，おなじみ[LINE Developers](https://developers.line.biz/ja/docs/messaging-api/generate-json-web-token/)に記載されているが，ここでは，自分がすでに行っている方法を記述する．

まず，適当なフォルダを作成し，そのフォルダ内で`npm init`を打ち込む．これにより，package.jsonが作成される．余談だが，React環境を作る場合，`create-react-app`から環境構築しているが，この`npm init`から始めて必要なパッケージをインストールして，環境を構築することもできる．

次は，下記コマンドでnode-joseをインストールする．

```
npm i node-jose
```

installは，iで省略できる．


その後，秘密鍵と公開鍵を作成するための，app.pyを作成する．

```
app.py

from jwcrypto import jwk
import json
key = jwk.JWK.generate(kty='RSA', alg='RS256', use='sig', size=2048)

private_key = key.export_private()
public_key = key.export_public()

print("=== private key ===\n"+json.dumps(json.loads(private_key),indent=2))
print("=== public key ===\n"+json.dumps(json.loads(public_key),indent=2))
```

vscodeのターミナルで`python app.py`と打ち込み，公開鍵と秘密鍵を生成する．ちなみにpythonは別途インストールしている前提．


その公開鍵をLINEの公式アカウント，正確にはMessaging APIのコンソールにて登録する必要がある．

まず，[LINE Developers](https://developers.line.biz/ja/)にとび，コンソールから以前作成したMessaging APIを選択する．チャネル基本設定から，アサーション署名キー「公開鍵を登録する」から，公開鍵を登録する．公開鍵は{}も含めて登録すること．

![公開鍵の登録](https://drive.google.com/uc?id=1Dcaq_bub4g4NBVdtDVXCD4XujmZqXicL&.png)

公開鍵の登録が完了すると，kidが発行されたことがわかる．次に，このkidと秘密鍵を用いて，JWTを生成する．このJWTを用いて，Messaging API用のチャネルアクセストークンを発行することで，メッセージのやり取りが可能になる．

それでは，createJWT.jsを作成する．

```
createJWT.js

let jose = require("node-jose");

let privateKey = `
{
  "alg": "",
  "d": "",
  "dp": "",
  "dq": "",
  "e": "",
  "kty": "",
  "n": "",
  "p": "",
  "q": "",
  "qi": "",
  "use": "",
    "kid": "公開鍵登録時に新しく発行されたパラメータ"
  }
`;

let header = {
  alg: "RS256",
  typ: "JWT",
  kid: "公開鍵登録時に新しく発行されたパラメータ",
};

let payload = {
  iss: "チャネルID",
  sub: "チャネルID",
  aud: "https://api.line.me/",
  exp: Math.floor(new Date().getTime() / 1000) + 60 * 30,
  token_exp: 60 * 60 * 24 * 30,
};

jose.JWS.createSign(
  { format: "compact", fields: header },
  JSON.parse(privateKey)
)
  .update(JSON.stringify(payload))
  .final()
  .then((result) => {
    console.log(result);
  });
```


それでは，さっそくfunctions/src/functions/sendMessage.tsを作成する．

