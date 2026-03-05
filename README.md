# たきふぉと — Photography Landing Page.

フォトグラファー・タキグチマサシの公式ランディングページです。

## 📁 ファイル構成

```
takiphoto/
├── index.html        # メインページ（これ1ファイルで完結）
├── images/           # 写真ファイルを入れるフォルダ（自分で作成）
└── README.md         # このファイル
```

## 🚀 GitHub Pages で公開する手順

### 1. GitHubにリポジトリを作成
1. [github.com](https://github.com) にログイン
2. 右上の「+」→「New repository」
3. Repository name: `takiphoto` または `<あなたのユーザー名>.github.io`
4. Public を選択 → 「Create repository」

### 2. ファイルをアップロード
```bash
git init
git add .
git commit -m "Initial commit: たきふぉと landing page"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/takiphoto.git
git push -u origin main
```

### 3. GitHub Pages を有効化
1. リポジトリの「Settings」タブ
2. 左メニュー「Pages」
3. Source: 「Deploy from a branch」
4. Branch: `main` / `/ (root)` を選択 → 「Save」
5. 数分後に `https://<ユーザー名>.github.io/takiphoto/` で公開完了！

## ✏️ カスタマイズ

### 写真を差し替える
`index.html` 内の `.portfolio-placeholder` の部分に `<img>` タグを追加：
```html
<img src="images/your-photo.jpg" alt="作品タイトル" style="width:100%;height:100%;object-fit:cover;">
```

### お問い合わせフォームを動作させる
[Formspree](https://formspree.io/) (無料) に登録して：
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

### 料金・テキストを編集
`index.html` をテキストエディタで開いて、各セクションの文章・金額を変更してください。

## 📬 Contact
- Email: takkysan0827@gmail.com
