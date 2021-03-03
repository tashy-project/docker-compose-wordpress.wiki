Welcome to the docker-compose-wordpress wiki!

wordpressのスケルトンアプリです。
テーマの編集等をローカル環境で行いたいが
MAMP,XAMPPを入れたくない場合やコンテナで運用したい場合を
想定して作成しました。

Docker公式ドキュメント翻訳（Deepl）で作成
mysql databaseの設定を一部変更しています。
基本的な作成方法についてはdocument.mdを参照ください。

wordpressは、wordpress ディレクトリに入っています。
wordpressディレクトリ以下にテーマや設定ファイル等が入っています
ディレクトリ名を変更したいときは丸ごと削除し、
docker-compose.ymlのボリュームと.gitignoreを編集して再度docker-compose upしてください。

databaseはバージョンをlatestにしています。(公式ドキュメントでは5.7)
LAMP・XAMPP環境のようにphpmyadminは入れていません。
起動時にはlocalhost:3307でアクセスできますので、
ローカル環境の[HeidSQL](https://forest.watch.impress.co.jp/library/software/heidisql/)
等のツールで編集してください。
初期パスワードはdocker-compose.ymlの設定を参照ください。

使い方
起動：docker-compose up (localhost:8000で起動し言語選択と初期ブログ設定からはじまります。)
終了：docker-compose down (dbのボリュームを削除したいときはオプションで　--volumes　を追加)

