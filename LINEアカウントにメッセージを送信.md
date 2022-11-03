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


その後，秘密鍵と公開鍵を作成するための，app.pyを作成する．コピペでよい．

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

それでは，createJWT.jsを作成する．コピペでよいが，空白のパラメーターであったりするところは，適宜入力．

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

作成終わったら，`node createJWT.js`でjavascriptファイルを実行できる．createJWTを実行すると，数字とアルファベットの羅列が出てくる．これがJWTである．

次に，下記コマンドをターミナルで打ち込み実行して，チャネルアクセストークンを作成する．詳しくは，[LINE Developersのチャネルアクセストークン発行](https://developers.line.biz/ja/reference/messaging-api/#issue-channel-access-token-v2-1)にある．

```
curl -v -X POST https://api.line.me/oauth2/v2.1/token \
-H 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=client_credentials' \
--data-urlencode 'client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer' \
--data-urlencode 'client_assertion={JWT}'
```

成功すると，access_tokenなどのデータが表示されると思うので，大事に保管しておこう．ちなみに，期限は30日なので，延長したい場合は再度行う必要がある．LINEメッセージ送信時には，このチャネルアクセストークンが必要なので，割と面倒．


# メッセージ送信関数の作成
書籍がデータベースに登録されたら，Lineのアカウントにメッセージを送信する機能をつくる．ちなみにだが，メッセージを送信できるアカウントは公式アカウントを友達登録しているアカウントのみである．そのため，Lineログイン時に特定の公式アカウントをフォローさせる機能がONになっているか確認しよう．まず．[LINE Developers](https://developers.line.biz/ja/)のコンソールにいき，LINEログインのチャネル基本設定タブにいく．そこで，下記画像のように，リンクされたボットに今回の公式アカウントが登録されているか見ることができる．登録されていなければ，選択して，登録しよう．

[!リンクされたボット](https://drive.google.com/file/d/1SfrGhV0AcwM9fDA599iEYTC7C2cNAKEp/view?usp=sharing)


以上の確認がとれたら，さっそくfunctions/src/functions/sendMessage.tsを作成と，.env，index.tsの修正を行う．

```
sendMessage.ts

import * as functions from "firebase-functions"
import * as line from "@line/bot-sdk"
import { TextMessage } from "@line/bot-sdk/dist"

import { FsBook } from "../types"

export const sendMessage = functions
  .region("asia-northeast1")
  .firestore.document("users/{sub}/books/{bid}")
  .onCreate(async (snap, context) => {
    const book = snap.data() as FsBook
    const sub = context.params.sub

    console.log(book.title)
    console.log(sub)

    const client = new line.Client({
      channelAccessToken: process.env.LINEBOT_ACCESSTOKEN,
    })

    const message: TextMessage = {
      type: "text",
      text: "書籍：" + book.title + "を登録しました。",
    }

    await client.pushMessage(sub, message)
    return
  })
```

```
index.ts

import * as functions from "firebase-functions"
import * as admin from "firebase-admin"
admin.initializeApp(functions.config().firebase)

// loginFuncのimport
import { loginFunc } from "./functions/loginFunc"
import { setBook } from "./functions/setBook"
import { sendMessage } from "./functions/sendMessage"

// firestoreデータベースの作成
export const db = admin.firestore()
// undefinedは登録しない設定
db.settings({ ignoreUndefinedProperties: true })

// index.ts上でexportした関数が，実際にクラウドサーバーにアップロードされる
export const login = loginFunc
export const set = setBook
export const send = sendMessage
```

```
.env

// 先ほど作成したアクセストークンを入れる
LINEBOT_ACCESSTOKEN=""
```

sendMessageについて簡単に説明すると，初めのonCreateは，firestoreのデータの追加を監視する関数で，データが追加されたときに実行される．監視先はusersコレクションの任意のドキュメントIDである{sub}のbooksコレクションの任意の{bid}となっている．追加されたデータはsnap.data()で取り出すことができ，context.paramasから追加されたドキュメントIDを取得できる．今回は，userIDとなるsubをとってきて，LINEメッセージを送信している．

メッセージ送信関数のclient.〇〇は様々あるため，深く説明しないが，簡単にかくとチャネルアクセストークンを引数として渡されたclientは個人やグループなどに対して，メッセージの送信を送ることができるという類のものだ．

[ここまでのコード](https://github.com/Wakabataku/tutorial-progress/releases/tag/v1.7)

次，[9. データベースに登録した書籍の確認と削除](https://github.com/Wakabataku/tutorial-redux-firebase/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%97%E3%81%9F%E6%9B%B8%E7%B1%8D%E3%81%AE%E7%A2%BA%E8%AA%8D%E3%81%A8%E5%89%8A%E9%99%A4)