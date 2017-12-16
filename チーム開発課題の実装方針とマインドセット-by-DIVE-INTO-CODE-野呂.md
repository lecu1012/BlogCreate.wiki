## 実際の開発と同じ形式で開発をしよう！

### Github リポジトリ環境及び Collaborators の整備
・メンバー内で issue を分担

### イシューを登録しメンバーをアサインしよう。
- できるだけ細かく登録すること。issue の書き出しには、 Markdown記法の利用が可能。 
- 参考元： 「Githubでの issue管理方法（サンプル）」 http://dev.classmethod.jp/tool/git/github-issue-driven-dev/

### コンフリクトは、発生させた本人が解決しよう。
- コンフリクトが起きている部分のコードを確認し、他の人が書いたコードの下に自分のコードを追記するなどして対処する。
- コンフリクトを起こさないように、こまめなpushとpullを常に心がける。

### issueごとに、pullrequestを出してメンバー間でレビューしよう。
- レビュー担当者に必ずレビューしてもらうようにすること。
 - 参考：「クックパッド開発者ブログ・たのしくなるコードレビュー」 http://techlife.cookpad.com/entry/2017/09/22/110000

### 開発プロセスを把握しよう。
1. GitHubにある masterブランチ を git pull origin master で pull する。初回はcloneする。
2. ローカルで master からブランチを切り、実装をする。
3. 実装が完了したら commitし、git push origin <イシュー名>でpushする
4. GitHub上で pullrequest を作成する
5. 評価者のレビューとmasterへのマージを待つ（待つ間、1から別のコードの作成を進めていても構わない）
6. マージを確認後、1に戻る
- pullrequestは出す前に必ず実装確認し、記述したコードにエラーがないことを確認すること。エラーの出るコードでpullrequestを出すのはご法度！

### 情報を検索する能力を高めよう。
- Google検索エンジンを用いたコード検索
- Github 内公開リポジトリを参考にしてのコード検索 
- 自分で調べ、自分でチーム内の課題を解決する問題解決能力を養うため。
- 「問題解決思考を養う」の定義 https://www.recruit-ms.co.jp/issue/feature/kaihatsu/200702/01.html

### デフォルトコードをメンテナンスしよう。
- アプリケーションを作成する際、.envの設定は基本的に最初に済ませておくこと
- タイムゾーンの設定は基本的に日本にしておくこと
config/application.rb
```
config.time_zone = 'Tokyo'
config.active_record.default_timezone = :local
```
- ログレベルはinfoにしておくこと
config/production.rb
```
config.log_level = :info
```