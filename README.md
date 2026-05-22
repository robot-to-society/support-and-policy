# support-and-policy

Robot to Society のアプリ向けサポートページ・プライバシーポリシーの集約サイト。GitHub Pages でホスティングする静的 HTML。

## URL

GitHub Pages を `main` ブランチのルートで有効にした想定（カスタムドメイン未設定）。

- トップ: <https://robot-to-society.github.io/support-and-policy/>
- 石油備蓄カウンター
  - トップ: `/oil-counter/`
  - サポート: `/oil-counter/support/`
  - プライバシーポリシー: `/oil-counter/privacy/`

ストア提出時の URL は上記の `support` と `privacy` を使う。

## 構成

```
.
├── index.html              # アプリ一覧
├── styles.css              # 共通 CSS（システムフォント, ダークモード対応）
├── .nojekyll               # GitHub Pages の Jekyll 処理を無効化
└── oil-counter/
    ├── index.html          # アプリ概要 + サポート/プライバシーへの導線
    ├── support/index.html  # FAQ・問い合わせ先（JP/EN）
    └── privacy/index.html  # プライバシーポリシー（JP/EN, PRIVACY.md と同内容）
```

## 新しいアプリを追加する

1. `<app-slug>/index.html`, `<app-slug>/support/index.html`, `<app-slug>/privacy/index.html` を作成（`oil-counter/` をコピーして書き換え）
2. ルートの `index.html` の `card-list` にエントリを追加
3. `styles.css` は共有

## GitHub Pages の有効化

リポジトリの Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)`。
