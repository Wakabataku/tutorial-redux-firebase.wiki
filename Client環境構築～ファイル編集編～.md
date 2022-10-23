# 環境構築～Client側ファイル編集編～

## package.jsonの編集とインストール

package.jsonのdepenciesとdevDepencies，esLintIgnoreを下記コードで上書き

```
"dependencies": {
    "@line/bot-sdk": "^7.5.0",
    "@reduxjs/toolkit": "^1.8.3",
    "@testing-library/jest-dom": "^5.16.5",
    "@testing-library/react": "^13.4.0",
    "@testing-library/user-event": "^13.5.0",
    "@types/jest": "^27.5.2",
    "@types/node": "^16.11.65",
    "@types/react": "^18.0.21",
    "@types/react-dom": "^18.0.6",
    "axios": "^0.27.2",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-redux": "^8.0.2",
    "react-router-dom": "^6.4.2",
    "react-scripts": "5.0.1",
    "redux": "^4.2.0",
    "redux-logger": "^3.0.6",
    "redux-persist": "^6.0.0",
    "styled-components": "^5.3.5",
    "typescript": "^4.8.4",
    "uuid": "^8.3.2",
    "web-vitals": "^2.1.4"
  },
"devDependencies": {
    "@types/react-redux": "^7.1.24",
    "@types/redux-logger": "^3.0.9",
    "@types/redux-persist": "^4.3.1",
    "@types/styled-components": "^5.1.26",
    "@types/uuid": "^8.3.4",
    "@typescript-eslint/eslint-plugin": "^5.30.5",
    "@typescript-eslint/parser": "^5.30.5",
    "eslint": "^8.19.0",
    "eslint-config-prettier": "^8.5.0",
    "eslint-plugin-react": "^7.30.1",
    "eslint-plugin-react-hooks": "^4.6.0",
    "prettier": "^2.7.1",
    "stylelint-config-prettier": "^9.0.3",
    "stylelint-config-recommended": "^8.0.0",
    "stylelint-config-styled-components": "^0.1.1",
    "stylelint-prettier": "^2.0.0",
    "stylelint-processor-styled-components": "^1.10.0"
  },
  "eslintIgnore": [
    "/jest.config.js"
  ]
```

その後，下記コマンド実行

`npm install`

これにより，package.jsonに記載されたパッケージ群を一気にインストールしてくれる

## eslint. prettier等の編集

プロジェクトのルートディレクトリ（create-react-appして作成されたフォルダにおける初めの階層）に.eslintrc.json, .prettierrc.json, stylelintrc.jsonを作成し，下記コードを入力する．

ショートカット：新しいファイルを作成するときは，F1キー入力後，【new file】を入力することで，現在選択されているフォルダ内で，ファイルを作成できる．現在選択されているフォルダを確認するためには，Ctrl + Bでvs codeの左のウィンドウを開けば，わかる．Ctrl + Qでフォルダを上下矢印で移動できる．つまり，左のウィンドウがなければ，Ctrl + Bで開いて，選択されているフォルダを確認し，それが自分の要求するフォルダでなければ，Ctrl + Qで移動．その後，F1キーで新しいファイルを作成する．F1キー後，【new folder】とすれば，新しいフォルダーを作成できる．

```
.eslintrc.json

{
  "root": true, // .eslintrc.jsがプロジェクトのルートに配置させているか（指定がないと上位階層へ設定ファイルを探索される）
  "env": {
    "browser": true,
    "node": true,
    "es6": true
  },
  "parser": "@typescript-eslint/parser", // ESLintにTypeScriptを理解させる
  "plugins": [
    "@typescript-eslint",
    "react",
    "react-hooks" // ESLintのTypeScriptプラグインのルールを適用できる様にする（/eslint-pluginは省略可）
  ],
  "extends": [
    "eslint:recommended", // ESLintのJavaScriptルールセットを適用
    "plugin:@typescript-eslint/eslint-recommended", // eslint:recommendedに含まれるルールを型チェックでカバーできるものは無効化
    "plugin:@typescript-eslint/recommended", // 型チェックが不要なルールを適用
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "prettier"
  ],
  "rules": {
    "react/jsx-uses-react": "off",
    "react/react-in-jsx-scope": "off",
    // 親コンポーネントからそのままpropsを子に渡せるようにする
    "react/prop-types": "off"
  }
}
```

```
.prettierrc.json

{
  "semi": false,
  "singleQuote": false
}
```

```
stylelint.json

{
  "extends": ["stylelint-config-styled-components", "stylelint-config-prettier"]
}
```

## firebase等のファイルを編集
`firebase init`をすでに行っているため，firebase.jsonがルートディレクトリに作成されている．これを下記コードで書き換える．

```
firebase.json

{
  "functions": {
    "ignore": [
      "node_modules",
      ".git",
      "firebase-debug.log",
      "firebase-debug.*.log"
    ],
    "predeploy": "npm --prefix \"$RESOURCE_DIR\" run build"
  },
  "hosting": {
    "public": "build",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  },
  "emulators": {
    "functions": {
      "port": 5001
    },
    "hosting": {
      "port": 5000
    },
    "ui": {
      "enabled": true
    }
  }
}

```

## hostingのデプロイ
設定が完了したので，ここで一度デプロイできるか確認する

ターミナルで

`npm run build'

`firebase deploy --only hosting'

を行う．Deploy completeが出れば完了．
そしたら，https://{projectID}.firebaseapp.com/にアクセス

{projectID}のところは，firebaseプロジェクト作成時に与えられたID．
わからなければ，[Firebaseのリンク](https://console.firebase.google.com/?hl=ja)へとんで，プロジェクト選択し，下記画面のfirebaseapp.comのところをクリックすればよい．

![firebase hosting](https://drive.google.com/uc?id=1flTa2zkttmS2ug2YSzvG-lRzEYIzx_lq&.png)


次，[storeの追加とコンポーネント微追加](https://github.com/Wakabataku/tutorial-redux-firebase/wiki/store%E3%81%AE%E8%BF%BD%E5%8A%A0%E3%81%A8%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E5%BE%AE%E8%BF%BD%E5%8A%A0)


