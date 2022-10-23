# atomicデザインとは

atomicデザインとは，基本的にatoms, molecules, organisms, templates, pagesに沿ってコンポーネントを作成していくという開発・設計方針．
習うより慣れろがというチュートリアルなので，さっそく作ろう．

# organisms/BookSearchFormの追加とボタンの作成

　作りたい機能とデザインを持ったコンポーネントがatomicのどれにあたるか悩んだらorganismsとしてつくることをおすすめする．
organismsなら，そこから細かくしたり，上位となるtemplatesに格上げしたり，あとから融通が利きやすい．ということで，今回も書籍を検索するコンポーネントをorganismsで作り，その後分割していくという方針をとる．

　src/components/organisms/BookSearchForm.tsxをCtrl + Qでエクスプローラを開きつつ，選びつつ，任意のフォルダを選んで，F1キーでnew folder, new fileからフォルダとファイル作成する．

```
BookSearchForm.tsx

import React from "react"
import styled from "styled-components"

const BookSearchForm: React.FC = () => {
  const onClick = () => {
    console.log("clicked!!")
  }
  return (
    <BookSearchFormWrapper>
      <div className="el_Btn">
        <a onClick={() => onClick()}>検索</a>
      </div>
    </BookSearchFormWrapper>
  )
}

const BookSearchFormWrapper = styled.div`
  & {
    .el_Btn {
      border: 1.5px solid #333;
      width: fit-content;
    }
    .el_Btn a {
      margin: 0 auto;
      text-align: center;
      padding: 5px 15px;
      width: 100px;
      max-width: 100%;
      color: #333;
      font-size: 14px;
      font-weight: 500;
    }
  }
`

export default BookSearchForm
```

```
App.tsx

import React from "react"
import styled from "styled-components"

import BookSearchForm from "../organisms/BookSearchForm"

const App: React.FC = () => {
  return (
    <AppWrapper>
      <BookSearchForm />
    </AppWrapper>
  )
}

const AppWrapper = styled.div``

export default App
```

　App.tsxも`<h1>Hello</h1>`のところを変更．画面を確認すると，layoutの左端に検索ボタンがあって，クリックするとF12で開くことで見れるコンソール欄にclicked!と表示されていることがわかる．`<a onClick>`とすることで，クリックされるたびに呼び出す関数を規定している，今回は，`() => onClick()`なので，上にあるonClick関数を呼び出している．

　console.log()はコンソール画面にログを出力する関数だ．ROS_INFOと同じ．今回は，clicked!なので，`<a></a>`で囲まれた検索というところをクリックするとclicked!というログを出力するようになっている．つまり，ボタンの作成は，ボタンを使うのではなく，クリック後の動作を規定することでボタンという機能を実現している．

　HTMLでは，最初からボタンの機能を有した<button>タグもあるが，これを使用することは少なく，クリックした後の処理を別途規定することで実現することが多い．理由は，その方が自由なデザインを作成できるから．

![Button clicked](https://drive.google.com/uc?id=1EkLEPvGV3f0ZtQyPV0XW29dxls2w6bEZ&.png)


# 検索フォームの作成

 次は，検索フォームをBookSearchフォームに作る．

```
BookSeatchForm.tsx

import React, { useState } from "react"
import styled from "styled-components"

const BookSearchForm: React.FC = () => {
  const [word, setWord] = useState<string>("")

  const onClick = () => {
    console.log("clicked!!")
  }

  const onChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setWord(e.target.value)
    console.log(e.target.value)
  }

  return (
    <BookSearchFormWrapper>
      <div className="el_searchForm">
        <input type="text" onChange={(e) => onChange(e)} />
      </div>
      <div className="el_Btn">
        <a onClick={() => onClick()}>検索</a>
      </div>
    </BookSearchFormWrapper>
  )
}

const BookSearchFormWrapper = styled.div`
  & {
    .el_Btn {
      border: 1.5px solid #333;
      width: fit-content;
    }
    .el_Btn a {
      margin: 0 auto;
      text-align: center;
      padding: 5px 15px;
      width: 100px;
      max-width: 100%;
      color: #333;
      font-size: 14px;
      font-weight: 500;
    }
  }
`

export default BookSearchForm
```

　主な相違点としては，reactからuseStateをimportしている点と，BookSearchForm関数内において，onChange関数が増え，returnにinputタグが含まれているという点がある．画面上では，検索フォームのようなコンポーネントが新たに出現している．

　また，F12キーを押して，デバッグウィンドウを開いた状態で，検索フォーム上で文字やら何やらを入力してみる．そうすると，1文字打つごとにログに出力されていることがわかる．まさに，onChangeが発火している．inputの毎度の変化を

`<input type="text" onChange={(e) => onChange(e)}/>`

として，変数eをonChange関数にわたし，`e.target.value`をログに出力しているため，毎回の変化が，目で見てわかるようになっている．

　ちなみに，onClickやonChangeはデフォルトで備わっている機能であり，引数に渡されるeの内容も基本的に決められている．誤解を恐れずにいえば，inputタグにおいて，値のstring情報がすでに内包されているオブジェクトを引数として，持つことができるということ．ここらへんは，使い続けないとわからないと思うので，今は理解しなくても大丈夫．

　setWordの解説は次の節で行う．

![onChangeEvent](https://drive.google.com/uc?id=1BEVKVMMBYDZuCHPEVGOaTs--qoVI6mGq&.png)


# ボタンと検索フォームのatoms化

　ここから，ボタンと検索フォームを使いまわしできるように，atoms化する．これを行うことで，クリックされたら何か関数を起動するボタン，文字が入力されるたびに何か関数を起動するフォームなどのように，普遍化して使いまわすことができる．「何か関数」の関数は引数として渡してあげればよい．

src/components/atoms/Button.tsx, SearchForms.tsxを作成．

```
Button.tsx

import React from "react"
import styled from "styled-components"

const Button: React.FC<{
  props: {
    onClick: () => void
    text: string
  }
}> = ({ props }) => {
  return (
    <ButtonWrapper>
      <div className="el_Btn">
        <a onClick={props.onClick}>{props.text}</a>
      </div>
    </ButtonWrapper>
  )
}

const ButtonWrapper = styled.div`
  width: fit-content;
  & {
    .el_Btn {
      border: 1.5px solid #333;
    }
    .el_Btn a {
      margin: 0 auto;
      text-align: center;
      padding: 5px 15px;
      width: 100px;
      max-width: 100%;
      color: #333;
      font-size: 14px;
      font-weight: 500;
    }
  }
`

export default Button
```

```
SearchForm.tsx

import React from "react"
import styled from "styled-components"

const SearchForm: React.FC<{
  props: {
    onChange: (word: string) => void
  }
}> = ({ props }) => {
  return (
    <SearchFormWrapper>
      <div className="el_searchForm">
        <input type="text" onChange={(e) => props.onChange(e.target.value)} />
      </div>
    </SearchFormWrapper>
  )
}

const SearchFormWrapper = styled.div`
  width: fit-content;
`

export default SearchForm

```

```
BookSearchForm.tsx

import React, { useState } from "react"
import styled from "styled-components"

import Button from "../atoms/Button"
import SearchForm from "../atoms/SearchForm"

const BookSearchForm: React.FC = () => {
  const [word, setWord] = useState<string>("")

  const onClick = () => {
    console.log("clicked!!")
  }

  const onChange = (word: string) => {
    setWord(word)
    console.log(word)
  }

  return (
    <BookSearchFormWrapper>
      <SearchForm props={{ onChange: (word) => onChange(word) }} />
      <Button
        props={{
          text: "検索",
          onClick: () => onClick(),
        }}
      />
    </BookSearchFormWrapper>
  )
}

const BookSearchFormWrapper = styled.div``

export default BookSearchForm
```

　ButtonとSearchFormコンポーネントをatoms化することにより，o/BookSearchFormが簡素になったことがわかる．また，以降atomsコンポーネントはa/，organismsコンポーネントはo/というような表記であらわす．

　次に，`[word setWord] = useState()`について説明するため，Buttonをクリックしたときの関数であるBookSearchForm内のonClickを修正する．

```
BookSearchForm.tsx

import React, { useState } from "react"
import styled from "styled-components"

import Button from "../atoms/Button"
import SearchForm from "../atoms/SearchForm"

const BookSearchForm: React.FC = () => {
  // useState関数はreactにもとから備わっている関数で，
  // 変数と変数のような関数を定義できる
  // 変数はconstとあるように変更はできないが，変数のような関数（今回はsetWord）を
  // 用いて，値を更新できる
  const [word, setWord] = useState<string>("")

  const onClick = () => {
    console.log(word + "で検索!")
  }

  const onChange = (word: string) => {
    // ここでsetWordを用いてwordを更新している
    setWord(word)
    console.log(word)
  }

  return (
    <BookSearchFormWrapper>
      <SearchForm props={{ onChange: (word) => onChange(word) }} />
      <Button
        props={{
          text: "検索",
          onClick: () => onClick(),
        }}
      />
    </BookSearchFormWrapper>
  )
}

const BookSearchFormWrapper = styled.div``

export default BookSearchForm
```

　onClickのログ出力にwordを用いた．これにより，検索ボタンをクリックすると，「〇〇で検索!」というログが出力される．
これは，onChangeで変数の値を更新して，onClickで変数を出力するという役割の分担ができている．

　また，ButtonとSearchFormがatomsでコンポーネント化されているため，あらゆる関数を与えることができる．
これは，a/Button.tsx, SearchForm.tsx内ではデザインを定義し，機能はその上の階層で行うという責任の切り分けにつながる．

#  moleculesの追加

　これまではorganismsとatomsしか使用していなかったが，実際アプリを作る際には，organisms, molecules, atomsを頻繁に使うことになる．チュートリアルを進める前に，それら3つの機能について，簡単に説明したい．

atoms：基本的なデザインと機能担う．機能となる関数は，atoms内で規定せず，引数として受け取るのが望ましい．
　
molecules: atomsを2~3含んだコンポーネントである．連結して機能するatomsなどをuseStateなどで，つないだりする．先ほどBookSearchFormはmoleculesということになる．

organisms: 主にstoreとのやりとりを担う．これは，後ほど扱う．

　src/components/molecules/InputForms.tsxの作成とBookSearchForm.tsxの修正．

```
InputForm.tsx

import React, { useState } from "react"
import styled from "styled-components"

import Button from "../atoms/Button"
import SearchForm from "../atoms/SearchForm"

const InputForm: React.FC<{
  props: {
    // 引数にはonSubmitボタンをとっている
    // これは，クリックしたときの処理がstore操作に影響することを想定しているため
    // 検索フォームがあって，ボタンをクリックしたら，何か処理を行うというのは定番であるため，
    // 何か処理する関数というのをonSubmitで使用する
    onSubmit: (word: string) => void
  }
}> = ({ props }) => {
  // useStateをBookSearchFormではなく，molecules/InputFormに移した．
  // moleculesはuseStateなどを使って，atomsコンポーネントつなぐ役割を果たすため
  const [word, setWord] = useState<string>("")

  return (
    <InputFormWrapper>
      <div className="bl_input">
        <p>書籍検索</p>
        <div className="el_searchFormWrapper">
          <SearchForm
            props={{
              onChange: (word: string) => setWord(word),
            }}
          />
        </div>
        <div className="el_buttonWrapper">
          <Button
            props={{
              // ボタンをクリックした後の処理がSearchFormでsetWordされたワードをつかって，
              // 何か処理するという流れになっている
              onClick: () => props.onSubmit(word),
              text: "検索",
            }}
          />
        </div>
      </div>
    </InputFormWrapper>
  )
}

const InputFormWrapper = styled.div`
  width: fit-content;
  & {
    .el_searchFormWrapper {
      display: inline-block;
    }

    .el_buttonWrapper {
      display: inline-block;
    }
  }
`

export default InputForm
```

```
BookSearchForm.tsx

import React from "react"
import styled from "styled-components"

import InputForm from "../molecules/InputForms"

const BookSearchForm: React.FC = () => {
  // molecules/InputFormにuseStateの役割を任せたため，
  // 関数内がすっきりした

  // ただ，クリックした後の処理はorganisms側で対応する．
  // なぜなら，まだ実装していないが，クリック後の処理はstore操作を想定しているため
  const onClick = (word: string) => {
    console.log(word + "で検索!")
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

　InputSearchFormにuseState，検索フォームに入力される単語を逐次更新していく役割，を委任したため，BookSearchFormがすっきりした．ここまでのコンポーネントの役割を整理すると

organisms/BookSearchForm: 検索フォームをクリックした後の処理を規定

molecules/InputSearchForm: 検索フォームに入力される文字列を取得

atoms/Button, SearchForm: 基本デザイン


# 上位コンポーネントからのデザイン操作

atomicデザインは各コンポーネントでデザインを規定しているが，まったく同じデザインではなく，少し異なるデザインに変えて使いまわしたいということがある．
そこで，moleculesとatomsでは，より上位のコンポーネントからデザイン操作できるように，classNameを引数にとるとよい(moleculesは絶対ではない)．


まずは，Buttonについて変更する．また，新しいファイルsrc/lib/addClass.tsを作成する．

```
addClass.ts

// 特に解説なし
// わからないかもしれないけど，とりあえず作成して使っていこう
export const addClass = (
  existClassName: string,
  newClassName: string | undefined
): string => {
  return newClassName ? newClassName + " " + existClassName : existClassName
}
```

```
Button.tsx

import React from "react"
import styled from "styled-components"

import { addClass } from "../../lib/addClass"

const Button: React.FC<{
  props: {
    onClick: () => void
    text: string
    className?: string
  }
}> = ({ props }) => {
  const className = addClass("el_Btn", props.className)
  return (
    <ButtonWrapper>
      <div className={className}>
        <a onClick={props.onClick}>{props.text}</a>
      </div>
    </ButtonWrapper>
  )
}

const ButtonWrapper = styled.div`
  width: fit-content;
  & {
    .el_Btn {
      border: 1.5px solid #333;
    }
    .el_Btn a {
      margin: 0 auto;
      text-align: center;
      padding: 5px 15px;
      width: 100px;
      max-width: 100%;
      color: #333;
      font-size: 14px;
      font-weight: 500;
    }
  }
`

export default Button
```

これによりButton.tsxのデザインを外から変更できるようになった．
例えば，InputForm.tsxを以下のように修正すると検索ボタンの中身が変化する．

```
InputForm.tsx

import React, { useState } from "react"
import styled from "styled-components"

import Button from "../atoms/Button"
import SearchForm from "../atoms/SearchForm"

const InputForm: React.FC<{
  props: {
    // 引数にはonSubmitボタンをとっている
    // これは，クリックしたときの処理がstore操作に影響することを想定しているため
    // 検索フォームがあって，ボタンをクリックしたら，何か処理を行うというのは定番であるため，
    // 何か処理する関数というのをonSubmitで使用する
    onSubmit: (word: string) => void
  }
}> = ({ props }) => {
  // useStateをBookSearchFormではなく，molecules/InputFormに移した．
  // moleculesはuseStateなどを使って，atomsコンポーネントつなぐ役割を果たすため
  const [word, setWord] = useState<string>("")

  return (
    <InputFormWrapper>
      <div className="bl_input">
        <p>書籍検索</p>
        <div className="el_searchFormWrapper">
          <SearchForm
            props={{
              onChange: (word: string) => setWord(word),
            }}
          />
        </div>
        <div className="el_buttonWrapper">
          <Button
            props={{
              // ボタンをクリックした後の処理がSearchFormでsetWordされたワードをつかって，
              // 何か処理するという流れになっている
              onClick: () => props.onSubmit(word),
              text: "検索",
              className: "el_submitBtn",
            }}
          />
        </div>
      </div>
    </InputFormWrapper>
  )
}

const InputFormWrapper = styled.div`
  width: fit-content;
  & {
    .el_searchFormWrapper {
      display: inline-block;
    }

    .el_buttonWrapper {
      display: inline-block;
    }

    .el_submitBtn {
      a {
        color: #fff;
        font-weight: 900;
      }
      background-color: red;
      cursor: pointer;
    }
  }
`

export default InputForm
```

違いは，el_submitBtnを追加して，デザインをInputFormWrapper内で規定したことだ．
この中身の書き方とかは，自分も調べながらなので，正直教えることは厳しい．
「css 色の変え方」とか「css 横並びのさせ方」などの毎回ググりながらやっているのが現状．かなしみ．

以上を確認出来たら，`.el_submitBtn`のcursor以外は削除しよう．
同じようにSearchFormも引数にクラス名をとれるようにする．

```
SearchForm.tsx

import React from "react"
import styled from "styled-components"

import { addClass } from "../../lib/addClass"

const SearchForm: React.FC<{
  props: {
    onChange: (word: string) => void
    className?: string
  }
}> = ({ props }) => {
  const className = addClass("el_searchForm", props.className)
  return (
    <SearchFormWrapper>
      <div className={className}>
        <input type="text" onChange={(e) => props.onChange(e.target.value)} />
      </div>
    </SearchFormWrapper>
  )
}

const SearchFormWrapper = styled.div`
  width: fit-content;
`

export default SearchForm
```

以上で，終了．お疲れさまでした．


# すいません．追記させてください．

以上のコンポーネントは，以下の問題があることに気付いたため，追記します．

1. inputフォームが16px以下のため，iPhoneで操作したときに著しく使いにくくなる．
2. PCでEnter, スマホで改行を押したときにも検索が行われる方が使いやすい．

ということで，src/components/molecules/InputForm.tsxとatoms/SearchForm.tsxの修正版を記載するので，もう少しお付き合いを．

```
InputForm.tsx

import React, { useState } from "react"
import styled from "styled-components"

import Button from "../atoms/Button"
import SearchForm from "../atoms/SearchForm"

const InputForm: React.FC<{
  props: {
    // 引数にはonSubmitボタンをとっている
    // これは，クリックしたときの処理がstore操作に影響することを想定しているため
    // 検索フォームがあって，ボタンをクリックしたら，何か処理を行うというのは定番であるため，
    // 何か処理する関数というのをonSubmitで使用する
    onSubmit: (word: string) => void
  }
}> = ({ props }) => {
  // useStateをBookSearchFormではなく，molecules/InputFormに移した．
  // moleculesはuseStateなどを使って，atomsコンポーネントつなぐ役割を果たすため
  const [word, setWord] = useState<string>("")

  // Enterをクリック，スマホでは改行を押下したときに検索が実行される
  const onEnterDown = (key: string) => {
    if (key !== "Enter") return
    props.onSubmit(word)
  }

  return (
    <InputFormWrapper>
      <div className="bl_input">
        <p>書籍検索</p>
        <div className="el_searchFormWrapper">
          <SearchForm
            props={{
              onChange: (word: string) => setWord(word),
              // Enter押下時に発火する関数を追加
              onKeyDown: (key) => onEnterDown(key),
            }}
          />
        </div>
        <div className="el_buttonWrapper">
          <Button
            props={{
              // ボタンをクリックした後の処理がSearchFormでsetWordされたワードをつかって，
              // 何か処理するという流れになっている
              onClick: () => props.onSubmit(word),
              text: "検索",
              className: "el_submitBtn",
            }}
          />
        </div>
      </div>
    </InputFormWrapper>
  )
}

const InputFormWrapper = styled.div`
  width: fit-content;
  & {
    .el_searchFormWrapper {
      display: inline-block;
    }

    .el_buttonWrapper {
      display: inline-block;
    }

    .el_submitBtn {
      cursor: pointer;
    }
  }
`

export default InputForm

```

```
SearchForm.tsx

import React from "react"
import styled from "styled-components"

import { addClass } from "../../lib/addClass"

const SearchForm: React.FC<{
  props: {
    onChange: (word: string) => void
    // 引数にonKeyDownを追加
    onKeyDown: (key: string) => void
    className?: string
  }
}> = ({ props }) => {
  const className = addClass("el_searchForm", props.className)
  return (
    <SearchFormWrapper>
      <div className={className}>
        <input
          type="text"
          onChange={(e) => props.onChange(e.target.value)}
          // onKeyDownを追加
          onKeyDown={(e) => props.onKeyDown(e.key)}
        />
      </div>
    </SearchFormWrapper>
  )
}

const SearchFormWrapper = styled.div`
  width: fit-content;
  & {
    input {
      font-size: 16px;
    }
  }
`

export default SearchForm
```

以上！お疲れさまでした！

次，[Redux本番とコンポーネント応用編](https://github.com/Wakabataku/tutorial-redux-firebase/wiki/Redux%E6%9C%AC%E7%95%AA%E3%81%A8%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E5%BF%9C%E7%94%A8%E7%B7%A8)．







