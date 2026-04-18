# mimu share docs

株式会社 mimu が公開するセミナー資料・配布資料などを集約した静的サイトです。

公開URL: https://mimu-share-doc.vercel.app

## ディレクトリ構成

```
mimu-share-doc/
├── index.html              # 入口（公開資料の目次）
├── seminars/               # セミナー資料
│   └── <YYYY-MM-DD-slug>/
│       └── index.html
├── vercel.json             # Vercel設定（cleanUrls / trailingSlash）
└── README.md
```

## 公開フロー

1. 実作業は各プロジェクトフォルダ（Obsidian vault 等）で行う
2. 公開できる状態になったら、このリポジトリの `seminars/<slug>/index.html` にコピー
3. `index.html`（入口）に新規資料へのリンクを追記
4. `git commit && git push` → Vercelが自動デプロイ

## URL 規則

| コンテンツ | パス例 |
|---|---|
| セミナー | `/seminars/2026-04-17-fellows/` |

※ `vercel.json` の `cleanUrls: true` により `.html` は省略可

## 新しいセミナー資料の追加手順

```bash
# 1. ディレクトリ作成
mkdir -p seminars/YYYY-MM-DD-slug

# 2. 資料をコピー（ファイル名は index.html に）
cp /path/to/source.html seminars/YYYY-MM-DD-slug/index.html

# 3. ルート index.html に doc-card を追加

# 4. コミット＆プッシュ
git add .
git commit -m "Add: YYYY-MM-DD セミナー資料"
git push
```

## 将来追加予定のディレクトリ

- `handouts/` — 配布資料
- `proposals/` — 提案書・LP
- `reports/` — レポート

© 2026 mimu Inc.
