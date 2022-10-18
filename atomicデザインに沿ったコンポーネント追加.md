# atomicデザインとは

簡単にかくと，基本的にatoms, molecules, organisms, templates, pagesに沿ってコンポーネントを作成していくという開発・設計方針．
習うより慣れろがというチュートリアルなので，さっそく作ります．

# organisms/BookSearchFormの追加とボタンの作成

作りたい機能とデザインを持ったコンポーネントがatomicのどれにあたるか悩んだらorganismsとしてつくることをおすすめする．
organismsなら，そこから細かくしたり，上位となるtemplatesに格上げしたり，あとから融通が利きやすい．ということで，今回も書籍を検索するコンポーネントをorganismsで作り，その後分割していくという方針をとる．
src/components/organisms/BookSearchForm.tsxをCtrl + Qでエクスプローラを開きつつ，選びつつ，任意のフォルダを選んで，F1キーでnew folder, new fileからフォルダとファイル作成すること．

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

App.tsxも`<h1>Hello</h1>`のところを変更．画面を確認すると，layoutの左端に検索ボタンがあって，クリックするとF12で開くことで見れるコンソール欄にclicked!と表示されていることがわかる．<a onClick>とすることで，クリックされるたびに呼び出す関数を規定している，今回は，() => onClick()なので，上にあるonClick関数を呼び出している．

console.log()はコンソール画面にログを出力する関数だ．ROS_INFOと同じ．今回は，clicked!なので，<a>で囲まれた検索というところをクリックするとclicked!というログを出力するようになっている．つまり，ボタンの作成は，ボタンを使うのではなく，クリック後の動作を規定することでボタンという機能を実現している．HTMLでは，最初からボタンの機能を有した<button>タグもあるが，これを使用することは少なく，クリックした後の処理を別途規定することで実現することが多い．理由は，その方が自由なデザインを作成できるから．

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

違うところを観察しよう．まず，reactからuseStateをimportしている．BookSearchForm関数内では，onChange関数が増え，returnにinputタグが含まれている．

