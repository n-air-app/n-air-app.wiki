# HTTP連携

コメントをHTTP連携により出力します。

コメントが出力毎に１件ずつ設定されたURLへhttpでの接続・送信を行います。

## 設定

<img width="791" alt="windy local 2024-09-03 14-29-19" src="https://github.com/user-attachments/assets/37743dde-5b4f-44fa-a01e-8020fb611c4c">


設定>コメント>HTTP連携 にて設定します。


### 設定内容

名称 | 設定内容
---|---
Method | HTTP通信のメソッドを指定します。 --:通信しません。 GET,POST,PUT: それぞれのメソッドにより通信します。
URL | 送信先のURLを指定します
Body | POST,PUT の場合にこちらをbodyとして送信します。  ヘッダは `Content-Type: application/json` としていますのでJSON形式にて入力してください
 
### 置換キーワード

URL,Body では `{}` で囲まれたキーワードをコメント内容にて置換します。

例)  

設定内容 `text={comment}`
コメント内容が `hello` の場合  
`text=hello`
として出力されます。
URLにおいてはURLエンコードされます。

キーワード | 内容
---|---
id | コメントのID コメント毎にユニークです
comment | コメント内容
userId | ユーザーID
name | ユーザー名
isOwner | オーナーのコメントの場合 "true" そうでない場合 "false"
isPremium | プレミアムの場合 "true" そうでない場合 "false" 
isAnonymous | 不特定ユーザーの場合 "true" そうでない場合 "false"
type | コメントのtype　以下の値のいずれかになります  normal operator system emotion info gift nicoad gameUpdate invisible unknown n-air-emulated


---

以下は他のアプリケーションを伴うためサポート外となります。  
お問い合わせ・ご質問にお答えすることは難しいのでご協力とご理解をお願い致します。

---

### 棒読みちゃん連携

[棒読みちゃん](https://chi.usamimi.info/Program/Application/BouyomiChan/) 
によりコメントの読み上げが出来ます。

棒読みちゃんを起動し、設定>アプリケーション連携にて、HTTP連携が作動していることを確認します。

![image](https://github.com/user-attachments/assets/f7391a61-23c3-4cab-8c31-1ea7f2754c66)


#### N-Air側の設定

この場合、ポートは 50080、同一PC上で起動しているのでhostはlocalhostとなるので  
設定>コメント>HTTP連携 にて以下の設定を行います。

名称　| 内容　
---|---
Method | GET
URL | `http://localhost:50080/Talk?text={comment}`
Body | 無記入

連携が成功していると「テスト」ボタンにて「テストコメントです」という文章が読み上げられます。

棒読みちゃんはプラグインによりその他の色々な音声合成ソフトと連携できます。

その他のアプリケーションについてはそれぞれのドキュメントを参考に設定してください。

