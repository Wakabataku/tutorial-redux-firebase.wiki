# アプリの概要

今回作成するアプリは，

1. 書籍を検索する機能
2. 書籍をデータベースに読み出し，書き込み，削除する機能
3. Lineログイン機能
4. データベースに書籍が登録されたらラインメッセージを送信する機能

を含む．このなかで，1だけログインしていなくても利用できることに注意．システム構成は以下の図であらわされる．

![system](https://drive.google.com/uc?id=1ZCJNAPNQd25xmDEeNMLyzDUq8wFAIm9l&.png)

数字付きのものは順番をあらわしていて，ついていないものは順不同である．つまり，データベースを直接いじって，書籍を登録すれば，メッセージが送信されるし，
書籍の検索もいつでもできる．それでは，順番にコードを追っていこう．


# storeの作成
Reduxはstore, actionなどで構成されている．webでもわかりやすく解説されているため，ここでは割愛．
実際に，繰り返し作った方が早かったりする．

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

ここまででエラーは消えているはず．`npm run start`すれば，エラーなく実行できるか調べられる．


# storeの導入
storeとは，実質，どこでも更新可能なグローバル変数の集合みたいなもの．でも，storeにある変数を使用するためには，うまいこと導入してやらないといけない．
それをやる．src/index.tsxを編集．そして，src/components/pages/Layout.tsxの追加．フォルダは新たに作成．
