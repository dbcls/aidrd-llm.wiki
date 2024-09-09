
## Difyの起動とRAGの実行まで

* Difyの起動は、以下のように行う（前提：Dockerのインストール）
 * 参考URL: https://zenn.dev/acntechjp/articles/79e4b4abfb2112

```
git clone https://github.com/langgenius/dify.git # リポジトリのクローン
cd dify/docker                                   # dockerディレクトリに移動
cp .env.example .env                             # 環境変数の定義ファイルをテンプレートからコピー
docker compose up -d                             # コンテナ群の起動
```



* 起動後、ブラウザでアクセスするとアカウントの作成とログインを求められるので、ユーザ名とパスワードを入力してログインする。
![image](https://github.com/user-attachments/assets/d05ee2a1-880a-463c-b7bc-1668d9a38641)

### OpenAI APIの利用準備

* ログイン後、右上のユーザ名をクリック→Settingsを選択する
![image](https://github.com/user-attachments/assets/ddeaa6e6-90c8-4d68-aac2-b1a77de4d4c5)

* "Model Provider"メニューを選択肢、OpenAIないしはAzure OpenAI APIを追加する。この際、OpenAIのAPIキーなどを入力する。
![image](https://github.com/user-attachments/assets/ea0cff7c-fcb5-476a-9ed6-abc42bede89b)

### 根拠資料の追加

* モデルが追加できたら、メインメニューに戻ってKnowledgeタブを開き、Create Knowledgeを選択する
![image](https://github.com/user-attachments/assets/9691adf6-de36-489d-ac1b-f693a53ead2a)

* 最初からImport from fileが選択されているので、根拠資料とするファイルをアップロードして、Nextをクリックする。
  * 今回は、東京都の難病医療費助成 https://www.hokeniryo.metro.tokyo.lg.jp/kenkou/nanbyo/portal/seido/josei.html の内容をPDF化したものと、同じページ上に配置されていたPDF https://www.hokeniryo.metro.tokyo.lg.jp/kenkou/nanbyo/portal/seido/josei.files/iryohigoannnai.pdf をアップロードした。
![image](https://github.com/user-attachments/assets/eed47e10-6554-403c-acc5-edba61ab376f)


* アップロード後、インデックス作成時のオプションを選択できるが、すべてデフォルト値のまま Save & Processをクリックする（OpenAI APIが使えるようになっていれば、Index modeはデフォルトでHigh Qualityになっているはず）
 
![image](https://github.com/user-attachments/assets/3cf08c5f-f763-47e5-81ef-6df21a05dc6a)

* すぐにインデックス作成が始まるので、完了まで待つ。

![image](https://github.com/user-attachments/assets/2560de25-bdab-4de1-b634-42e9ea60976e)

### チャットボットの作成

* インデックスの作成が完了したら、いよいよチャットボットを作る。Studioタブを選択してから、Create from Blankを選択する。
![image](https://github.com/user-attachments/assets/bd258c72-e925-47ef-b874-e90bc7dc17a5)

* 入力ダイアログが立ち上がるので、チャットボットの名前だけ入力してCreateをクリック
![image](https://github.com/user-attachments/assets/6c0cbdba-37ef-4083-9eaa-d316064ce05b)

* 以下のような画面に切り替わるので、ContextのAddをクリックする
![image](https://github.com/user-attachments/assets/3214126e-c366-4957-8527-3a8701ea43d5)

* 先ほど作成したインデックスが表示されるので、選択状態にしてからAddをクリックする

![image](https://github.com/user-attachments/assets/cee240ea-d142-4f12-bbc4-61869b269a69)

* 設定変更を反映するために、右上のPublish→Updateをクリックする（Updateしなくてもその場で試すことはできるが、ブラウザをリロードしたりすると設定した内容が消える）

![image](https://github.com/user-attachments/assets/586cd62d-bc9d-40f7-b5db-37fd79026959)

* これで準備が完了したので、チャットウィンドウ内のテキストボックス（右下）に質問を入力して送信する。

![image](https://github.com/user-attachments/assets/e7d625bc-dc9b-43c7-870a-91f4eaa84bbf)

* 回答が表示される。

![image](https://github.com/user-attachments/assets/d384854a-5502-4564-a91a-30b6cd47fc96)

* Citationsの部分の資料をクリックすると、回答にあたってどのチャンクを参照したかを確認することができる

![image](https://github.com/user-attachments/assets/c907d088-aa5e-4bae-9587-578514ce5450)
