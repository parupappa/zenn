# zenn

[Zenn](https://zenn.dev) の記事を GitHub 連携で管理するリポジトリです。
`main` ブランチに push すると、Zenn 側に自動で反映されます。

主なトピック: Google Cloud / GKE / Kubernetes / Terraform / Datadog / Observability

## Directory structure

```
.
├── articles/            # 記事 (1 記事 = 1 ファイル)
│   └── <slug>.md
├── books/               # 本
├── images/              # 記事で使う画像
│   └── <slug>/          # 記事の slug ごとにディレクトリを分ける
│       └── <name>.png
└── package.json         # zenn-cli
```

> [!NOTE]
> Zenn の仕様上、`articles/` 配下はサブディレクトリを作らずフラットに配置します。

## Getting started

```bash
npm install
```

| やりたいこと | コマンド |
| --- | --- |
| プレビュー (http://localhost:8000) | `npm run preview` |
| 記事を作成 | `npm run new:article -- --slug <slug>` |
| 本を作成 | `npm run new:book -- --slug <slug>` |
| 記事一覧を表示 | `npm run list` |

## Writing guide

### 記事の作成から公開まで

1. `npm run new:article -- --slug <slug>` で `articles/<slug>.md` を作成
2. `npm run preview` で見た目を確認しながら執筆
3. Front Matter の `published` を `true` にして `main` に push

```yaml
---
title: "記事タイトル"
emoji: "🚀"
type: "tech"          # tech: 技術記事 / idea: アイデア
topics: ["gke", "kubernetes"]
published: false      # true にすると公開
---
```

### 命名ルール

- **slug**: 英小文字・数字・ハイフンで 12〜50 文字 (例: `datadog-gpu-monitoring`)
  - slug はそのまま公開 URL になるため、**公開済み記事の slug は変更しない**
- **画像**: `images/<slug>/` に置き、ファイル名は英数字・ハイフンのみ (日本語・スペースは使わない)

### 画像の参照

記事からは `/images/` から始まる絶対パスで参照します。

```markdown
![説明文](/images/<slug>/architecture.png)
```

- 対応形式: `.png` `.jpg` `.jpeg` `.gif` `.webp` (1 ファイル 3MB まで)
- 相対パス (`../images/...`) は Zenn 上で表示されないので使わない

## References

- [Zenn CLI で記事・本を管理する方法](https://zenn.dev/zenn/articles/zenn-cli-guide)
- [GitHub リポジトリで Zenn のコンテンツを管理する](https://zenn.dev/zenn/articles/connect-to-github)
- [Zenn のマークダウン記法一覧](https://zenn.dev/zenn/articles/markdown-guide)
