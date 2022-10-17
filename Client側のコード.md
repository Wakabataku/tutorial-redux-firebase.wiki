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
import { getBooksRequest } from "../lib/getBooksRequest"
import { AxiosResponse } from "axios"

export interface VolumeInfo {
  title: string
  subtitle: string
  description: string
  imageLinks: {
    thumbnail: string
    smallThumbnail: string
  }
}

export interface BookItem {
  id: string
  volumeInfo: VolumeInfo
}

interface ErrorMessage {
  e_message: string | undefined
}

interface ClientError extends ErrorMessage {
  status: boolean
}

interface State {
  loading: boolean
  books: {
    items: BookItem[]
  }
  error: ClientError
}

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

export const getBooks = createAsyncThunk<
  any,
  { value: string },
  { rejectValue: ErrorMessage }
>("GOOGLE_BOOKS/GET_EVENT", async (props, { rejectWithValue }) => {
  try {
    const result: AxiosResponse<{ item: BookItem[] }> = await getBooksRequest(
      props.value
    )
    return result.data
  } catch (e: any) {
    return rejectWithValue(e.response.data as ErrorMessage)
  }
})

export const bookSlice = createSlice({
  name: "book",
  initialState: initialState,
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(getBooks.pending, (state) => {
      state.loading = true
      state.error.e_message = undefined
      state.error.status = false
    })
    builder.addCase(
      getBooks.fulfilled,
      (state, action: PayloadAction<{ item: BookItem[] }>) => {
        state.loading = false
        state.books = Object.assign({}, state.books, action.payload)
      }
    )
  },
})

export default bookSlice.reducer

```

