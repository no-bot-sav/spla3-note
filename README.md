# スプラ3 攻略ノート

非公式のスプラトゥーン3攻略まとめサイトです。閲覧は誰でも、追加・編集はリポジトリの持ち主ができます。

## 公開する（PCで1回だけ）
1. GitHub Desktop で「File → New repository」。名前は例として `spla3-note`。
2. 「Show in Explorer（Finder）」で開いたフォルダに、このZIPの中身をすべて入れる。
3. 左下の Summary に「初回公開」と入力して「Commit」→「Publish repository」。
   無料プランは **Keep this code private のチェックを外す**（非公開だと Pages が使えません）。
4. ブラウザで GitHub のリポジトリを開き、Settings → Pages → Source「Deploy from a branch」→ `main` / `/(root)` → Save。
5. 数分後、`https://ユーザー名.github.io/spla3-note/` で表示されます。このURLを第三者に共有します。

## サイトから直接追加できるようにする（PC・スマホ）
1. GitHub の Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token
2. Repository access: **Only select repositories** → このリポジトリだけ
3. Permissions → Repository permissions → **Contents: Read and write**。有効期限を設定して作成
4. 公開ページの「⚙ 設定」で「編集モード」にチェックし、トークンを貼って保存（端末ごとに1回）

「保存する」を押すと GitHub に直接コミットされます。

> **GitHub Desktop を使う前に必ず「Fetch origin → Pull origin」をしてください。** サイトから保存した分を取り込まずに編集すると衝突します。

### トークンを使わない方法
編集モードで追加 →「下書き（書き出し）」で `data.json` を保存 → リポジトリのフォルダに上書き → GitHub Desktop で Commit / Push。
下書きはその端末のブラウザにだけ残ります。

## 長い全文を取り込む
1. 「＋追加」→「ChatGPTの回答・全文ファイルを取り込む」
2. `.txt` / `.md` を選ぶか、全文を貼って「③ 入力欄に反映」
3. 表・見出し・URL・画像リンクはそのまま表示されます。画像はコピーせず元のURLから表示するため、後で見えなくなることがあります
4. 取り込むと「まだ公開しない」にチェックが入ります。公開してよいと確認できたら外して保存してください

下書きはそのブラウザにだけ保存されます。元のファイルは消さないでください。

## Tampermonkey（PC）
1. ブラウザに Tampermonkey を入れる。Chrome系は拡張機能の設定で「ユーザースクリプトを許可」（または「デベロッパーモード」）をオンにする
2. Tampermonkey の「新規スクリプトを追加」に `splatoon3-helper.user.js` の中身を全部貼って保存
3. X・YouTube・ChatGPT の左下の「📥」ボタン、または Tampermonkey メニューの「このページを攻略ノートに追加」
4. 初回だけ公開URLを聞かれます。追加画面が開くので、内容を直して「保存する」

文章を選択してから押すと、その部分も一緒に送ります。

### ChatGPTの共有リンクから取り込む（PC）
1. 共有リンク（`https://chatgpt.com/share/…`）をブラウザで開く
2. 画像が表示されるまで下までスクロールする
3. 左下の「📥 回答をノートへ」を押す（全回答が取り込まれます。一部だけなら選択してから）

URLを貼るだけでは読み込めません。スマホは回答の「コピー」ボタンで全文を貼ってください。

## スマホ
- Android（Chrome）: 公開ページを開き、メニューの「ホーム画面に追加」→「インストール」。他のアプリの「共有」に「攻略ノート」が出れば、そこから送れます。
- iPhone: リンクをコピー →「＋追加」→「コピーしたURLを貼り付け」。
  ホーム画面に追加した版とSafariは保存場所が別なので、トークンは使う方で設定してください。

## 載せるときの注意
- **ゲーム画面**: 任天堂の[ガイドライン](https://www.nintendo.co.jp/networkservice_guideline/ja/)を確認してください。営利目的でないことなどの条件があります。
- **他の人の画像・文章**: URLを書いても自由に転載できるわけではありません。保存して載せず、リンクや公式の埋め込みで紹介してください。
- **ChatGPTのまとめ**: 内容や出典URLが誤っていることがあります。出典を開いて確認してからチェックを入れてください（未確認の記事には印が付きます）。
- 公開リポジトリなので、下書き以外の保存内容（過去の版を含む）は誰でも見られます。
- 同じ `ユーザー名.github.io` の別ページは、ブラウザ保存のトークンを読める場所にあります。信用できないスクリプトを同じアカウントで公開しないでください。
