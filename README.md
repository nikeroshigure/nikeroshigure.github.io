# ゲーム広場（GitHub Pages公開用）

ブラウザでそのまま遊べるゲーム2本（三択ロース／カエルジャンプ）のホームページです。
GitHub Pagesで無料公開できます。スマホのブラウザでも手順を進められますが、ファイルのドラッグ＆ドロップはPCの方が楽です。

## 公開手順

### 1. GitHubアカウントを作る
- https://github.com/ を開いて「Sign up」からアカウントを作成します。
- ユーザー名がそのままURLになります（例：ユーザー名が `nikkero` なら `https://nikkero.github.io/`）。公開されてもいい名前を選びましょう。

### 2. リポジトリを作る
- ログイン後、右上の「＋」→「New repository」を押します。
- **Repository name に「ユーザー名.github.io」と入力**します（例：`nikkero.github.io`）。ここが一番大事です。ユーザー名と一字一句同じにしてください。
- 「Public」のまま、「Create repository」を押します。

### 3. ファイルをアップロードする
- 作ったリポジトリの画面で「Add file」→「Upload files」を押します。
- このフォルダの中身を**全部**（`index.html`、`santakurosu`、`kaeru-jump`、`assets`、`.nojekyll`、`README.md`、`LICENSES.md`）ドラッグ＆ドロップします。
  - フォルダごとではなく、**中身**を入れてください。`index.html` が一番上に来る形が正解です。
  - `.nojekyll` は名前がドットで始まる隠しファイルです。見当たらない場合は、ファイル選択画面で隠しファイルを表示するか、後から「Add file」→「Create new file」で名前 `.nojekyll` の空ファイルを作ってください。
- 下の「Commit changes」を押します。

### 4. GitHub Pagesを有効にする
- リポジトリの「Settings」→ 左メニューの「Pages」を開きます。
- 「Build and deployment」の Source で「Deploy from a branch」を選びます。
- Branch は「main」、フォルダは「/ (root)」を選んで「Save」を押します。

### 5. 公開URLを開く
- 数分待つと `https://ユーザー名.github.io/` でホームページが公開されます。
- ゲーム単体は `https://ユーザー名.github.io/santakurosu/` と `https://ユーザー名.github.io/kaeru-jump/` です。このURLをXなどに貼ると、og.jpgの画像付きで表示されます。
- すぐ開けない・古い表示のときは、少し待ってから再読み込みしてください。

## 更新方法
- 新しいファイルをもらったら、リポジトリで「Add file」→「Upload files」から、同じ名前のファイルを上書きアップロードして「Commit changes」を押すだけです。
- 数分で公開ページにも反映されます。表示が変わらないときはブラウザのキャッシュが残っていることがあるので、再読み込みやシークレットモードで確認してください。

## 中身
- `index.html` … ゲーム一覧ホームページ（GAME SELECT）
- `santakurosu/` … 三択ロース
- `kaeru-jump/` … カエルジャンプ
- `assets/` … 画像とthree.js
- スコアやランキングは各自のブラウザ内（localStorage）に保存されます。みんなで共有されるランキングではありません。

## 注意書き
ここに掲載されているゲーム・画像・音声・文章など、すべてのコンテンツの権利は制作者に帰属します。無断転載・複製・改変・再配布・商用利用は禁止です。また、AI学習への利用、およびAIへの画像・素材の読み込み（アップロード・入力）も禁止します。
