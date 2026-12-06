# qiita

Qiita記事で使う画像置き場。

## 置き方

- 記事ごとにフォルダを作る: `qiita/<記事スラッグ>/`
  - 記事スラッグは英小文字とハイフンのケバブケース（例: `muse-sync-intro`）
- 画像ファイル名は内容が分かる名前にする（例: `fig1-architecture.png`, `screenshot-preview.png`）

## 参照URL

記事のMarkdownからは raw URL で参照する。

```
https://raw.githubusercontent.com/kaichi2024/share/main/qiita/<記事スラッグ>/<ファイル名>
```

## 注意

- このリポジトリは Public のため、画像を置いた時点で画像自体は公開状態になる。記事を限定共有で投稿する直前に置くこと。
- 記事ファイル（.qpost）の保管はこのリポジトリではなく、既存の sandbox リポジトリ側で行う。
