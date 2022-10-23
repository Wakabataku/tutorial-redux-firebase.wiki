# Client側の山場

このページでは，アプリからGoogleのBooks APIというサービスにアクセスして，その結果をweb上で表示するというザ・webアプリという点を習得する．
また，それにともないReduxのstore操作などを行うため，まずはReduxという動きについて10分くらい調べてみよう．おそらくイメージはつかないし，意味も分からないと思うが，一度目を通すだけでも，全然違う．ただ．1時間も2時間も調べなくて大丈夫．絶対，使った方が早いので．

簡単に，下記は本ページでつくる機能の図．適宜，解説時に引用するから今は．ざっくりを見れば大丈夫．

![Redux01](https://drive.google.com/uc?id=1xPPsNaE_SAuWDdAaEgdN5GM9N30lkTod&.png)

ちなみにAPIとはApplication Programming Interfaceの略で，プログラミングするときに便利なアプリとの接点みたいな意味と解釈しているが，詳しいことは自分も知らないです．


# storeの更新

storeの変数を更新する機能を追加する．そのために，src/lib/getBooksRequest.tsを追加するのと，storeを修正する．

```
getBooksRequest.ts

import axios, { AxiosResponse } from "axios"

export const getBooksRequest = async (
  value: string
): Promise<AxiosResponse> => {
  // Google Books APIのURL
  const baseUrl = "https://www.googleapis.com/books/v1/volumes"

  // google books apiには以下の形式で問い合わせする
  const params = {
    q: `intitle:${value}`, // 検索キーワード。intitle:で書籍名が対象に
    Country: "JP", // 国の指定。JPで日本の指定
    maxResults: 40, // 取得する検索件数。10~40件を指定可。デフォルトは10件
    startIndex: 0, // ページングのページ数を指定。0-index
  }

  // axiosはapiなどに問い合わせする際に用いるパッケージ
  // 非同期で得られた結果をそのままreturnしている
  return await axios.get(baseUrl, { params: params })
}
```

```
store.ts

import { createAsyncThunk, createSlice, PayloadAction } from "@reduxjs/toolkit"
import { AxiosResponse } from "axios"

import { getBooksRequest } from "../lib/getBooksRequest"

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

// getBooksのAsyncアクション
export const getBooks = createAsyncThunk<
  // returnする変数の型
  { item: BookItem[] },
  // 引数の型
  { value: string },
  // エラーの型
  { rejectValue: ErrorMessage }
>("GOOGLE_BOOKS/GET_EVENT", async (props, { rejectWithValue }) => {
  // エラーの可能性がある処理はtry{}catch(e:any){}で囲む
  try {
    // 非同期で(awaitを使って)getBooksRequestを実行
    const result: AxiosResponse<{ item: BookItem[] }> = await getBooksRequest(
      props.value
    )
    // result.dataをreturnすることで，apiから得られた検索結果をreturnできる
    return result.data
  } catch (e: any) {
    return rejectWithValue(e.response.data as ErrorMessage)
  }
})

// このcreateSlice内で，上で設定したloading, books.item, errorの更新方法を規定できる
export const bookSlice = createSlice({
  name: "book",
  initialState: initialState,
  reducers: {},
  // 非同期のアクション（getBooks関数)の起動時，成功時，失敗時の処理はextraReducerに記載する
  extraReducers: (builder) => {
    // 起動時（pending)
    builder.addCase(getBooks.pending, (state) => {
      // loading: trueにすることで，現在はBooks APIからデータ取得中であることを示している
      state.loading = true
      // エラーメッセージを初期化
      state.error.e_message = undefined
      state.error.status = false
      // 現在の検索結果を初期化
      Object.assign(state.books, { items: [] })
    })

    // 成功時
    builder.addCase(
      getBooks.fulfilled,
      // 成功時はreturn result.dataとして，検索結果が返ってくる
      // returnの内容はaction.payload.〇〇とすることでアクセスできる
      // PayloadAcion<>は，returnされるときの型を規定している
      (state, action: PayloadAction<{ item: BookItem[] }>) => {
        // 成功したためloadingはfalseに
        state.loading = false
        // 現在のstoreの状態に成功したデータをaction.payloadを用いて更新をかけている
        Object.assign(state.books, action.payload)
      }
    )
  },
})

export default bookSlice.reducer
```

今回作成したところは，先ほどの図で示すと下記になる．

![Redux02](https://drive.google.com/uc?id=1DoHC6Hv-MwRHEiNJES1zcydWcstoUlZE&.png)

webページ上から，検索しろと指示された後の処理をつくった．これにより，webページ上から指示がきたら，storeの値を更新して，webページ上で検索結果を表示することができる．

# webページから検索しろと指示を送る

storeとのやり取りは，organisms上で行うことになっている，そのため，今回修正するのは，o/BookSearchForm.tsxである

```
BookSearchForm.tsx

import React from "react"
import styled from "styled-components"

import InputForm from "../molecules/InputForms"
// store.tsから指示を送るための関数をimport
import { useAppDispatch, AppDispatch } from "../../store/store"
// 指示の内容となるgetBooksのimport
import { getBooks } from "../../store/bookSlice"

const BookSearchForm: React.FC = () => {
  // molecules/InputFormにuseStateの役割を任せたため，
  // 関数内がすっきりした

  const dispatch: AppDispatch = useAppDispatch()

  // ただ，クリックした後の処理はorganisms側で対応する．
  // なぜなら，まだ実装していないが，クリック後の処理はstore操作を想定しているため
  const onClick = (word: string) => {
    console.log(word + "で検索!")

    // クリックされたら検索しろと指示を送る
    dispatch(getBooks({ value: word }))
  }

  return (
    <BookSearchFormWrapper>
      <InputForm props={{ onSubmit: (word) => onClick(word) }} />
    </BookSearchFormWrapper>
  )
}

const BookSearchFormWrapper = styled.div``

export default BookSearchForm
```


以上の修正をしたうえで，検索フォームに文字を打ち検索すると，F12で開けるコンソールにデータが更新されていることがわかる（下記添付図参照）．
ちなみに，rejectedが発生していたら，storeとgetBooksRequest.tsあたりが間違っている可能性があるため，よく見直そう．
しばらく考えてわからなければ，若林に連絡しよう．

![Redux03](https://drive.google.com/uc?id=1yrj3RaOUtYMbYIyu3V7TBtUIRWxXAAvH&.png)


# storeデータ表示するためのコンポーネント作成

データが更新されても，それを表示するコンポーネントがなければ，意味がないため，それを作る．今回も例のごとく，atomicデザインに沿ってつくるわけだが，最初はなれていないため，organismsからつくるのがよい．ということで，src/components/organisms/BookDisplay.tsxを作成．

F1を押して，new fileと入力してからファイルを作成すること．

作成中．

