# きまぐれ自由帳

ゲーム、イラスト、楽曲などの作品を掲載する、1ページ完結型の個人ポートフォリオサイトです。

「道具箱」から、制作向けの独立したツールページも利用できます。

## 公開URL・デプロイ

公式サイト: **https://kimagure-jiyucho.com/**

- ビルド不要の静的HTML / CSS / JavaScriptです。GitHub Pagesで `main` ブランチの `/` を公開しています。GitHub Actionsの独自ワークフローは不要です。
- ルートの `CNAME`（`kimagure-jiyucho.com`）は既存のCustom domain設定を維持するため、そのまま公開してください。DNS・PagesのCustom domain・Enforce HTTPSの変更は不要です。
- CSS・JavaScript・画像・ツールの相対パスは、そのまま新ドメインで利用できます。旧プロジェクト名をパスに追加しないでください。
- 公開ページはトップ、`tools/audio-converter/`、`tools/walk-editor/` の3ページです。各HTMLのcanonical・OGPと、`sitemap.xml`・`robots.txt`を新ドメインに統一しています。`index.html`付きのURLでも表示でき、canonicalはディレクトリURLを指します。
- OGP画像は既存の `images/hero-colored-pencil.png` を再利用しています。faviconとApple Touch Iconは、指定された「丸囲みの『き』と青い下線」の画像を使用しています。黒丸の外側だけを透過し、内側の白地と絵柄を保って32px・180pxに縮小しています。
- ドリンクラボの作品リンクは https://drink.kimagure-jiyucho.com/ です。その他の作品・外部サービスのリンクは従来どおりです。
- 公開後に `/` と両ツール、`sitemap.xml`・`robots.txt`、画像・アイコンの読み込みを確認してください。ブラウザやSNSのキャッシュには反映まで時間がかかる場合があります。
- 検索エンジンへの反映を促す場合は、新ドメインのSearch Consoleでサイトマップを送信してください。

### 検索結果・ブラウザタブのアイコン

- トップと両ツールは、同じ「丸囲みの『き』と青い下線」のPNGを参照します。小さい表示用に32px、検索用にも使える大きさとして180pxの既存画像を指定しています。
- アイコンのURLは固定し、相対パスで参照します。絵柄は変更せず、既存のApple Touch Iconを大きいPNGとして再利用しています。
- 別ホストの `drink.kimagure-jiyucho.com` は別リポジトリ `drink-lab` のHTMLでも指定が必要です。公開版には同じ32px・180pxの画像を同梱してください。
- Google検索への表示は再クロール後の判断になり、表示や即時反映は保証されません。必要ならSearch ConsoleのURL検査から、各ホストのトップページのインデックス登録をリクエストしてください。
- 参考：[Google検索のファビコン設定](https://developers.google.com/search/docs/appearance/favicon-in-search)。

既存ツールのテスト:

```sh
node --test tools/audio-converter/tests/*.test.mjs tools/walk-editor/tests/*.test.mjs
```

## ツクール音声変換帳

`tools/audio-converter/` に音声の一括変換ツールを追加しました。
`http://localhost:8000/tools/audio-converter/` で確認できます。

- 音声を端末内でOgg Vorbis / AAC-LC（m4a）へ一括変換。
- 形式判定、任意の音量調整・無音短縮、試聴、個別保存。
- 複数音源はZIPで保存。フォルダは入れず、2形式をZIP直下に並べます。
- ビルド不要。GitHub Pagesには同梱の`vendor/`を含めて公開してください。

使い方と構成は[ツールのREADME](tools/audio-converter/README.md)にまとめています。

## ローカルで確認する

歩行グラを端末内で編集する「[ツクール歩行グラ編集帳](tools/walk-editor/README.md)」も道具箱から利用できます。`tools/walk-editor/` を含めて公開してください。個人用の `tools/sprite-tool/` や素材・履歴は公開版に含みません。

`index.html` をブラウザで直接開くか、このフォルダで簡易Webサーバーを起動します。

```sh
python3 -m http.server 8000
```

その後、ブラウザで `http://localhost:8000` を開いてください。

## 作品を追加する

`script.js` の `works` 配列へ作品データを追加します。画像は `images/` に保存し、`image: "images/example.jpg"` のように相対パスで指定してください。画像を指定しない場合はカテゴリ別のプレースホルダーが表示されます。

## 外部リンクを変更する

`script.js` 冒頭の `socialLinks` 配列で、X・YouTube・ふりーむのURLを変更できます。各作品のリンクは `works` 配列内の `links` で設定します。
