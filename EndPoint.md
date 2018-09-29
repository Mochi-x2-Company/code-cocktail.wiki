### ユーザー
- ```/user```
  - ```GET``` : ユーザー一覧の取得
  - ```POST``` : ユーザーの新規作成

### ユーザー ID指定
- ```/user/:id```
  - ```GET``` : ユーザー情報の取得
  - ```POST``` : Coming soon...
  - ```PUT``` : ユーザー情報の更新
  - ```DELETE``` : ユーザーの削除

### コンテスト
- ```/contest```
  - ```GET``` : コンテスト一覧の取得
  - ```POST``` : コンテストの新規作成

### コンテスト ID指定
- ```/contest/:id```
  - ```GET``` : コンテスト問題一覧の取得
  - ```POST``` : comming soon...
  - ```PUT``` : コンテストの更新(rename等)
  - ```DELETE``` : コンテストの削除

### チーム
- ```/contest/team```
  - ```GET``` : チーム一覧の取得
  - ```POST``` : チームの新規作成

### チーム ID指定
- ```/contest/team/:id```
  - ```GET``` : チーム情報の取得
  - ```POST``` : coming soom...
  - ```PUT``` : チーム情報の更新
  - ```DELETE``` : チームの削除

### 問題
- ```/question```
  - ```GET``` : 問題一覧の取得
  - ```POST``` : 問題の新規作成

### 問題 ID指定
- ```/question/:id```
  - ```GET``` : 問題詳細の取得
  - ```POST``` : coming soom...
  - ```PUT``` : 問題の更新
  - ```DELETE``` : 問題の削除


### 実行(コンパイル)
- ```/run```
  - ```POST``` : 実行結果の取得
    ```
    ┬ return  
    ├ time
    └ output ┬ stdout
             └ error
    ```

### 正誤判定(実行)
- ```/judge```
  - ```POST``` : 実行結果および正誤判定の取得
    ```
    ┬ result
    ├ return
    ├ time
    └ output ┬ stdout
             └ error
    ```
## 静的ファイル
- ```/index.html```
  - トップページ
- ```/client.html```
  - 問題選択
  - ユーザ情報表示
  - チーム作成
- ```/code.html```
  - コーディング
- ```/admin.html```
  - 問題データの登録等