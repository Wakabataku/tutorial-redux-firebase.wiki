# アプリの概要

今回作成するアプリは，

1. 書籍を検索する機能
2. 書籍をデータベースに読み出し，書き込み，削除する機能
3. Lineログイン機能
4. データベースに書籍が登録されたらラインメッセージを送信する機能

を含む．このなかで，1だけログインしていなくても利用できることに注意．システム構成は以下の図であらわされる．
ぐちゃぐちゃしてる...

![system](https://drive.google.com/uc?id=1ZCJNAPNQd25xmDEeNMLyzDUq8wFAIm9l&.png)

数字付きのものは順番をあらわしていて，ついていないものは順不同である．つまり，データベースを直接いじって，書籍を登録すれば，メッセージが送信されるし，
書籍の検索もいつでもできる．順番にコードを追っていけば，必ず理解できるから，がんばろう！


# storeの作成
Reduxはstore, actionなどで構成されている．webでもわかりやすく解説されているため，ここでは割愛．ごめんなさい．
繰り返し作った方が早かったりするから．

まず，src/storeフォルダを作成．今後，/(スラッシュ)で区切られていた場合，それは階層を指す．
そのsrc/storeにおいて，store/bookSlice.ts, store.tsの2つのファイルを作成する．


```
bookSlice.ts

import { createAsyncThunk, createSlice, PayloadAction } from "@reduxjs/toolkit"

// ここから，型の宣言
// 書籍を検索を指示したときにかえってく書籍情報の型
export interface VolumeInfo {
  title: string
  subtitle: string
  description: string
  imageLinks: {
    thumbnail: string
    smallThumbnail: string
  }
}

// 書籍の型
// 書籍にはidがあって，情報がある
export interface BookItem {
  id: string
  volumeInfo: VolumeInfo
}

// エラーメッセージの型
// エラーの処理は自分も勉強中のためテキトー．とりあえず無視
interface ErrorMessage {
  e_message: string | undefined
}
// これも無視
interface ClientError extends ErrorMessage {
  status: boolean
}

// このスライスの型
// スライスも説明が難しいので，書きながら覚える方がよい
// 簡単にいうと，"book"という観測値は，loading, books.item, errorという状態をもっているということ
// つまり，book.loadingとすることで，どこからでもbookのloadingにアクセスできる
// book.loadingの状態更新方法は，このbookスライスで規定できる
interface State {
  loading: boolean
  books: {
    items: BookItem[]
  }
  error: ClientError
}

// bookスライスの初期値
const initialState: State = {
  loading: false,
  books: {
    items: [],
  },
  error: {
    status: false,
    e_message: undefined,
  },
}

// このcreateSlice内で，上で設定したloading, books.item, errorの更新方法を規定できる
export const bookSlice = createSlice({
  name: "book",
  initialState: initialState,
  reducers: {},
  // extraReducers: (builder) => { }
})

export default bookSlice.reducer  

```


```
store.ts

import { configureStore } from "@reduxjs/toolkit"
import { combineReducers } from "redux"
import { TypedUseSelectorHook, useDispatch, useSelector } from "react-redux"
import logger from "redux-logger"

// 上記で作成したbookSliceを読み込んでいる
import bookReducer from "./bookSlice"

// これ，これだけ覚える
// スライスを作成したら，storeのcombineReducerに組み込む
const rootReducer = combineReducers({
  book: bookReducer,
})

// あとは定型文
// 昔調べて，納得したけど，もう結構わすれて脳死で書いてる

export const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefaultMiddleware) => getDefaultMiddleware().concat(logger),
})

export type RootState = ReturnType<typeof store.getState>
export type RootKeyState = keyof RootState
export type AppDispatch = typeof store.dispatch

export const useAppDispatch = () => useDispatch<AppDispatch>()
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector

```

ここまででエラーは消えているはず．`npm run start`すれば，エラーなく実行されるか調べてみて．


# storeの導入
storeとは，実質，どこでも更新可能なグローバル変数の集合みたいなもの．でも，storeにある変数を使用するためには，うまいこと導入してやらないといけない．
それをやる．src/index.tsxを編集．そして，src/components/pages/Layout.tsxの追加作業を行う．

```
inde.tsx

import React from "react"
import ReactDOM from "react-dom/client"
import "./index.css"
import reportWebVitals from "./reportWebVitals"
import { Provider } from "react-redux"
import { BrowserRouter, Routes, Route } from "react-router-dom"

import { store } from "./store/store"
// App.tsxの階層も変更しよう
import App from "./components/pages/App"
// Layoutはこれから作成
import Layout from "./components/pages/Layout"

const root = ReactDOM.createRoot(document.getElementById("root") as HTMLElement)
root.render(
  // Providerで囲った部分において，storeにアクセスできるようになる
  // <BrowserRouter>と<Routes>, <Rout>はFunctions側のコード作成後の後半部で解説
  <Provider store={store}>
    <BrowserRouter>
      <Routes>
        <Route path={"/"} element={<Layout Main={App} />} />
      </Routes>
    </BrowserRouter>
  </Provider>
)

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals()
```

```
Layout.tsx

import React from "react"
import styled from "styled-components"

// Layoutは{Main: React.FC}を引数にとるコンポーネント
// つまり，コンポーネントを引数にとるコンポーネント
// コンポーネントとは，Web上に表示されている検索バーや問い合わせフォームなど，あらゆる一機能を持った部品のこと
// Layoutは額縁のような機能をもつ
const Layout: React.FC<{ Main: React.FC }> = ({ Main }) => {
  return (
    <LayoutWrapper>
      <header className="ly_header">
        <div className="ly_header_inner">{/* <Header /> */}</div>
      </header>
      <div className="ly_main">
        <Main />
      </div>
      {/* <Footer/> */}
    </LayoutWrapper>
  )
}

export default Layout

// LayoutWrapper内で，どのような額縁にするかを規定している
const LayoutWrapper = styled.div`
  .ly_header {
    width: 100%;
    padding-top: 20px;
    border-bottom: 1px solid #ddd;
  }
  .ly_header_inner {
    max-width: 700px;
    padding: 0 15px;
    margin: 0 auto;
  }
  .ly_main {
    max-width: 700px;
    margin: 0 auto;
    padding: 30px 40px;
  }
`
```

Layoutコンポーネントは額縁のような機能を有している．それを確かめるために，src/components/pages/App.tsxを編集する．
```
App.tsx

import React from "react"
import styled from "styled-components"

const App: React.FC = () => {
  return (
    <AppWrapper>
      <h1>Hello</h1>
    </AppWrapper>
  )
}

const AppWrapper = styled.div``

export default App
```

ここで，`npm run start`を行い，http://localhost:3000/が表示された画面で，F12を押下すると，下記画像の画面がでてくる．
そして，F12で出てきたウィンドウの赤枠のところをクリックし，Helloにカーソルを持っていくと，700×43と表示されているのがわかる．
これは，Layoutのところで，Mainを囲んでいる`<div className="ly_main">`のclassNameのmax-widthが700pxに設定されているためである．
つまり，Layoutの引数として割り当てられたコンポーネントは原則，中央から700px以内に収まる．これが額縁たる由縁．

![Hello](https://drive.google.com/uc?id=1XCzEZpF_0GVFaAOaAl0mYjeQZmIBCOpR&.png)

# Headerの追加

本ページの終わりに，Header.tsxを作成し，Layoutに入れてみようと思う．
src/components/templates/header.tsxを追加．Ctrl + Qでvscode上のエクスプローラを開いて，矢印でcomponentsフォルダに合わせる．その後，F1キーを押して，new folderでtemplatesを作成．同じように，F1キーでnew file1して，ファイル作成．何度も書くが，ショートカットがあるものは積極的に使っていこう．

```
Header.tsx

import React from "react"
import styled from "styled-components"

const Header: React.FC = () => {
  return (
    <HeaderWrapper>
      <h1>チュートリアル</h1>
    </HeaderWrapper>
  )
}

export default Header

const HeaderWrapper = styled.div`
  display: flex;
  justify-content: space-between;
`

```

``` 
Layout.tsx 

import React from "react"
import styled from "styled-components"

import Header from "../templates/Header"

// Layoutは{Main: React.FC}を引数にとるコンポーネント
// つまり，コンポーネントを引数にとるコンポーネント
// コンポーネントとは，Web上に表示されている検索バーや問い合わせフォームなど，あらゆる一機能を持った部品のこと
// Layoutは額縁のような機能をもつ
const Layout: React.FC<{ Main: React.FC }> = ({ Main }) => {
  return (
    <LayoutWrapper>
      <header className="ly_header">
        <div className="ly_header_inner">
          <Header />
        </div>
      </header>
      <div className="ly_main">
        <Main />
      </div>
      {/* <Footer/> */}
    </LayoutWrapper>
  )
}

export default Layout

// LayoutWrapper内で，どのような額縁にするかを規定している
const LayoutWrapper = styled.div`
  .ly_header {
    width: 100%;
    padding-top: 20px;
    border-bottom: 1px solid #ddd;
  }
  .ly_header_inner {
    max-width: 700px;
    padding: 0 15px;
    margin: 0 auto;
  }
  .ly_main {
    max-width: 700px;
    margin: 0 auto;
    padding: 30px 40px;
  }
`
```

以上，下記のようなページになれば終了．

![HeaderInLayout](https://drive.google.com/uc?id=1d8cXTRxmnUBVw5Qme_WsZtd39yfVQCPv&.png)

次，[4. atomicデザインに沿ったコンポーネント追加](https://github.com/Wakabataku/tutorial-redux-firebase/wiki/atomic%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E3%81%AB%E6%B2%BF%E3%81%A3%E3%81%9F%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E8%BF%BD%E5%8A%A0)
