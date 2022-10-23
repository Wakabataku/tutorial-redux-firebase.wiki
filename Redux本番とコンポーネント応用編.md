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

データが更新されても，それを表示するコンポーネントがなければ，意味がないため，それを作る．今回はいきなりatomicデザインで作成する．ということで，src/components/organisms/BookResults.tsxを作成．

F1を押して，new fileと入力してからファイルを作成する．

```
BookResults.tsx

import React from "react"
import styled from "styled-components"
import { useAppSelector } from "../../store/store"

import BookMedia from "../molecules/BookMedia"

const BookResults: React.FC = () => {
  const books = useAppSelector((state) => state.book.books)
  // books.itemsからidを取り除いたvolumeInfoだけを抜き出すことができる
  // そのため，volumeInfoはVolumeInfo[]型である
  const volumeInfo = books.items.map((item) => item.volumeInfo)

  return (
    <BookResultsWrapper>
      {/* volumeInfoは配列なので，mapで一つ一つにアクセスし，それぞれのvolumeInfoを<BookMedia>に渡している */}
      {volumeInfo.map((item, index) => {
        // Google APIから送られてくるvolumeInfoにはimageLinksのない書籍もあるため，その場合にはNo Imageの画像を出力するように設定
        const imgUrl =
          // imageLinksプロパティがvolumeInfoに含まれていれば,そのままvolumeInfo.imageLinks.thumbnailを表示し，
          // 含まれていなければ，No Imageが保存されているURLを使って，No Image画像を表示する
          "imageLinks" in item
            ? item.imageLinks.thumbnail
            : "https://drive.google.com/uc?id=1zuqJ4kYNcO5dijGJO8GHOszGBLhjUxdo&.png"
        return (
          <div key={index} className="el_bookMediaWrapper">
            <BookMedia
              props={{
                volumeInfo: item,
                imgUrl: imgUrl,
              }}
            />
          </div>
        )
      })}
    </BookResultsWrapper>
  )
}

export default BookResults

const BookResultsWrapper = styled.div``
```

```
BookMedia.tsx

import React from "react"
import styled from "styled-components"

import { VolumeInfo } from "../../store/bookSlice"
import BookInfo from "../atoms/BookInfo"

const BookMedia: React.FC<{
  props: {
    volumeInfo: VolumeInfo
    imgUrl: string
  }
}> = ({ props }) => {
  return (
    <BookMediaWrapper>
      <div className="el_bookMedia">
        <div className="el_bookImgWrapper">
          <img src={props.imgUrl} />
        </div>
        <div className="el_bookList">
          {/* 書籍の詳細を表示するatomsコンポーネント */}
          <BookInfo
            props={{
              volumeInfo: props.volumeInfo,
            }}
          />
        </div>
      </div>
    </BookMediaWrapper>
  )
}

export default BookMedia

const BookMediaWrapper = styled.div`
  & {
    .el_bookMedia {
      width: 100%;
      margin: 0 -100%;
      border-top: 1px solid #ddd;
      padding: 40px 100%;
    }
    .el_bookImgWrapper {
      & > img {
        max-width: 150px;
      }
      display: inline-block;
      width: fit-content;
      padding-right: 80px;
    }
    .el_bookList {
      display: inline-block;
      vertical-align: top;
      max-width: 50%;
    }
  }
`
```

```
BookInfo.tsx

import React from "react"
import styled from "styled-components"

import { VolumeInfo } from "../../store/bookSlice"

const BookInfo: React.FC<{
  props: {
    volumeInfo: VolumeInfo
  }
}> = ({ props }) => {
  return (
    <BookInfoWrapper>
      <p>【書籍名】</p>
      <div className="el_bookInfo">
        <p>{props.volumeInfo.title}</p>
        <p>{props.volumeInfo.subtitle}</p>
      </div>
      <p>【概要】</p>
      <div>
        <a>{props.volumeInfo.description}</a>
      </div>
    </BookInfoWrapper>
  )
}

export default BookInfo

const BookInfoWrapper = styled.div``
```

この状態で，`npm run start`して，localhostに接続し，キーワード検索すると，下記のような画面になると思う．

![BookResults](https://drive.google.com/uc?id=1GWToYfB-OHSa1k6xmU4S516mRzqvpy92&.png)


# モーダルの表示

表示された書籍結果の中から，一つ選択し，自分のデータベースへ送信する機能をつけるために，まず，書籍をクリックしたときに確認として表示されるモーダルウィンドウを作成する．

まずは，モーダルの基礎となるコンポーネントatoms/Modal.tsxを追加する．ただし，このコンポーネントは自分もう深く理解していないため，脳死でコピペしよう．

```
Modal.tsx

import React, { useRef, useEffect } from "react"
import styled from "styled-components"

const Modal: React.FC<{
  props: {
    component: JSX.Element
    onClickOutArea: () => void
  }
}> = ({ props }) => {
  const insideRef = useRef<HTMLDivElement>(null)

  useEffect(() => {
    //対象の要素を取得
    const el = insideRef.current

    //対象の要素がなければ何もしない
    if (!el) return

    //クリックした時に実行する関数
    const hundleClickOutside = (e: MouseEvent) => {
      if (!el?.contains(e.target as Node)) {
        //ここに外側をクリックしたときの処理
        console.log("外側をクリック")
        props.onClickOutArea()
      }
      //   else {
      //     //ここに内側をクリックしたときの処理
      //     console.log("内側をクリック")
      //   }
    }

    //クリックイベントを設定
    document.addEventListener("click", hundleClickOutside)

    //クリーンアップ関数
    return () => {
      //コンポーネントがアンマウント、再レンダリングされたときにクリックイベントを削除
      document.removeEventListener("click", hundleClickOutside)
    }
  }, [insideRef])
  return (
    <ModalWrapper>
      <div className="overlay">
        <div className="modalContent" ref={insideRef}>
          {props.component}
        </div>
      </div>
    </ModalWrapper>
  )
}

export default Modal

const ModalWrapper = styled.div`
  & .overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    z-index: 10000;
    justify-content: center;
  }
  & .modalContent {
    outline: 3px solid #ff0000;
    outline-offset: -3.35px;
    background-color: #fff;
    padding: 10px;
    border-radius: 3px;
    box-shadow: 0 10px 25px 0 rgba(0, 0, 0, 0.5);
  }
`
```

このModal.tsxは，引数にとったコンポーネントをモーダルウィンドウ上に表示するものだ．
だから，モーダルとして表示したいコンポーネントを渡してやればいい．

以下に，書籍を選択して，モーダルを表示するコンポーネントを追加，修正する．

Modal.tsxに渡すコンポーネントであるsrc/components/molecules/BookModal.tsxを追加する．そして，BookResults.tsxとBokMedia.tsxを修正する．

正直，わからないと思うので，まずは書き写して，結果を確認してみるといいかも．

```
BookModal.tsx

import React from "react"
import styled from "styled-components"

import Button from "../atoms/Button"

const BookModal: React.FC<{
  props: {
    bookIcon: JSX.Element
  }
}> = ({ props }) => {
  const onClickSubmit = () => {
    alert("（仮）書籍を登録しました。")
    console.log("submit!!")
  }
  return (
    <BookModalWrapper>
      <div className="el_bookModal">{props.bookIcon}</div>
      <div className="el_submitBtnWrapper">
        <Button
          props={{
            onClick: () => onClickSubmit(),
            text: "登録",
            className: "el_submitBtn",
          }}
        />
      </div>
    </BookModalWrapper>
  )
}

export default BookModal

const BookModalWrapper = styled.div`
  & {
    .el_bookModal {
      padding: 30px;
    }
    .el_submitBtnWrapper {
      margin: 0 auto;
      width: fit-content;
      cursor: pointer;
      padding-bottom: 20px;
    }
    .el_submitBtn {
      padding: 5px 10px;
    }
  }
`
```

```
BookResults.tsx

import React, { useState, useEffect } from "react"
import styled from "styled-components"
import { useAppSelector } from "../../store/store"

import BookMedia from "../molecules/BookMedia"
import BookModal from "../molecules/BookModal"
import Modal from "../atoms/Modal"

const BookResults: React.FC = () => {
  const books = useAppSelector((state) => state.book.books)
  // books.itemsからidを取り除いたvolumeInfoだけを抜き出すことができる
  // そのため，volumeInfoはVolumeInfo[]型である
  const volumeInfo = books.items.map((item) => item.volumeInfo)

  // Modalを表示するためには2つの状態を管理する必要がある
  // 表示するモーダルの内容を決定する状態[modal]
  const [modal, setModal] = useState<JSX.Element | false>(false)
  // そもそもモーダルを表示するかどうかの判断を担う状態[isModal]
  const [isModal, setIsModal] = useState<JSX.Element | false>(false)

  // 書籍が選択されたときに[modal]に表示すべきコンポーネントを設定する
  const onClickInMedia = (props: { imgUrl: string; title: string }) => {
    return setModal(
      <BookModal
        props={{
          bookIcon: (
            <div className="el_bookModalImgWrapper">
              <img src={props.imgUrl} />
              <p>{props.title}</p>
            </div>
          ),
        }}
      />
    )
  }

  // useEffectは，特定の状態を監視して，変化があれば画面を再表示させる命令を出す関数
  // ここでは最後に書かれている[modal]を対象としている
  // []と空白にすると画面が表示されたときに一度だけ関数を実行するという意味になる
  useEffect(() => {
    // useEffectは最初に画面が表示されたときにも実行される
    // もちろん最初は何も選択されていないため，実行してほしくない
    // だから，useStateでmodalは初期値falseを与えて，下記構文で初回は実行させないようにしている
    // if(!modal)は，modalが何か値を持っていたらfalse, nullやfalseのときは逆にtrueになってif後が実行される
    if (!modal) return
    // modalがセットされたら，isModalをセットする
    // これにより，isModalがtrue判定となり，{isModal ? isModal : <></>}の左側isModalが表示される
    setIsModal(
      <Modal
        props={{
          component: modal,
          // モーダルの外側をクリックしたら，setIsModalを使用して，isModalをfalseにする
          // これにより，isModalがfalseになり，{isModal ? isModal : <></>}の右側が表示される．つまり，何も表示されない
          onClickOutArea: () => setIsModal(false),
        }}
      />
    )
    // このmodalを監視している
    // クリックされると，setModal()でmodalが更新されるため，useEffectが発火する
  }, [modal])

  return (
    <BookResultsWrapper>
      {/* こいつがモーダルを表示するかしないかを決めている */}
      {isModal ? isModal : <></>}
      {/* volumeInfoは配列なので，mapで一つ一つにアクセスし，それぞれのvolumeInfoを<BookMedia>に渡している */}
      {volumeInfo.map((item, index) => {
        // Google APIから送られてくるvolumeInfoにはimageLinksのない書籍もあるため，その場合にはNo Imageの画像を出力するように設定
        const imgUrl =
          // imageLinksプロパティがvolumeInfoに含まれていれば,そのままvolumeInfo.imageLinks.thumbnailを表示し，
          // 含まれていなければ，No Imageが保存されているURLを使って，No Image画像を表示する
          "imageLinks" in item
            ? item.imageLinks.thumbnail
            : "https://drive.google.com/uc?id=1zuqJ4kYNcO5dijGJO8GHOszGBLhjUxdo&.png"
        return (
          <div key={index} className="el_bookMediaWrapper">
            <BookMedia
              props={{
                volumeInfo: item,
                imgUrl: imgUrl,
                // BookMediaにonClick関数を渡して，モーダルを表示できるようにする
                onClick: () =>
                  onClickInMedia({ imgUrl: imgUrl, title: item.title }),
              }}
            />
          </div>
        )
      })}
    </BookResultsWrapper>
  )
}

export default BookResults

const BookResultsWrapper = styled.div`
  & {
    .el_bookModalImgWrapper {
      & > img {
        display: block;
        max-width: 100px;
        margin: 0 auto;
      }
    }
  }
`
```

```
BookMedia.tsx

import React from "react"
import styled from "styled-components"

import { VolumeInfo } from "../../store/bookSlice"
import BookInfo from "../atoms/BookInfo"
import Button from "../atoms/Button"

const BookMedia: React.FC<{
  props: {
    volumeInfo: VolumeInfo
    imgUrl: string
    onClick: () => void
  }
}> = ({ props }) => {
  return (
    <BookMediaWrapper>
      <div className="el_bookMedia">
        <div className="el_bookImgWrapper">
          <img src={props.imgUrl} />
        </div>
        <div className="el_bookList">
          {/* 書籍の詳細を表示するatomsコンポーネント */}
          <BookInfo
            props={{
              volumeInfo: props.volumeInfo,
            }}
          />
          <div className="el_bookMediaSubmitBtnWrapper">
            <Button
              props={{
                text: "登録",
                onClick: () => props.onClick(),
                className: "el_bookMediaSubmitBtn",
              }}
            />
          </div>
        </div>
      </div>
    </BookMediaWrapper>
  )
}

export default BookMedia

const BookMediaWrapper = styled.div`
  & {
    .el_bookMedia {
      width: 100%;
      margin: 0 -100%;
      border-top: 1px solid #ddd;
      padding: 40px 100%;
    }
    .el_bookImgWrapper {
      & > img {
        max-width: 150px;
      }
      display: inline-block;
      width: fit-content;
      padding-right: 80px;
    }
    .el_bookList {
      display: inline-block;
      vertical-align: top;
      max-width: 50%;
    }
    .el_bookMediaSubmitBtn {
      cursor: pointer;
      background-color: #ea5549;
      border: 1px solid #ea5549;
      & > a {
        color: #fff;
        font-weight: 900;
        font-size: 16px;
      }
    }
    .el_bookMediaSubmitBtnWrapper {
      display: inline-block;
      padding: 30px 0px;
    }
  }
`
```

はい．モーダルの操作は難しい．うまくいけば，下記のように登録ボタンを押すと周囲が暗くなって選んだ書籍が出てくるはず．
そして，暗いところをクリックすると元の画面に戻って，登録をクリックするとアラートが出る．
実際は，登録をクリックするとデータベースに追加される仕様だが，まだサーバー側を作っていないため，これでよし．

![modal](https://drive.google.com/uc?id=11y54oDk3sFGRNqTbhxIwO_QRV_7jTy58&.png)

今回は少し複雑なので，下記画像を反時計回りから見てほしい．

ここで，重要なことが，modalはモーダルウィンドウに表示するコンポーネントをセットする仕事をしていて，isModalはモーダルウィンドウを表示するかしないかを決めているということ．処理の流れとしては，modalがセットされて，useEffectが検知し，モーダルウィンドウが表示される．その後，モーダルウィンドウの外側をクリックすると，isModalがfalseになって，モーダルが消える．ただし，この状態でも，modalは依然として，消えたモーダルウィンドウの中身を保持している．次，他の登録ボタンをクリックすると，別の書籍のモーダルウィンドウの中身がセットされる．また，それをuseEffectが検知するという流れ．

![モーダル処理の流れ](https://drive.google.com/uc?id=1irEV2sA6K5fE0m2jDkE8yuS1BqRg0UVS&.png)

# 最後にスタイルを整えて完了

