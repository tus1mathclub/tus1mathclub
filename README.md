# 東京理科大学 神楽坂 Ⅰ部数学研究部 公式サイト

https://tus1mathclub.github.io/tus1mathclub/

GitHub Pages（`main` ブランチの `/(root)`）で公開しています。Jekyll でビルドされます。

## 構成

| パス | 内容 |
|---|---|
| `_config.yml` | サイト名・連絡先などの全体設定 |
| `_layouts/default.html` | 全ページ共通の枠（ヘッダー・メニュー・フッター） |
| `_data/menu.yml` | メニュー項目 |
| `_data/schedule.yml` | スケジュール |
| `_data/seminars.yml` | ゼミ一覧 |
| `_data/faq.yml` | よくある質問 |
| `assets/css/style.css` | スタイル |
| `*.html` | 各ページの本文 |
| `ridaisai/` | 理大祭の資料 |
| `googlee6c318e547406c70.html` | Google Search Console の所有権確認用（削除しないこと） |

ページの文章やゼミ・FAQなどの項目は、基本的に `_data/` のファイルを編集すれば反映されます。

数研ノートの記事（PDF）と一覧は別リポジトリ [tus1mathclub/articles](https://github.com/tus1mathclub/articles) で管理しており、`articles.html` が `/articles/articles.json` を読み込んで表示します。

## 管理

- Organization「tus1mathclub」で管理しています。編集権限が必要な場合は Owner に招待を依頼してください。
- 2026年12月に個人アカウントから Organization へ移行し、Jekyll 構成に作り直しました。
