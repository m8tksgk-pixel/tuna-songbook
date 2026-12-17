# tuna-songbook
TuNA Songbook (歌う曲・キー管理)

- 公開URL：https://m8tksgk-pixel.github.io/tuna-songbook/
- データの正本：このリポジトリの data.json（Claudeに「〇〇を足して」と言えばここに追加される）
- 同期（2026-12-18〜）：アプリを開いた時・画面に戻った時（1分に1回まで）に data.json を読み、
  - 端末に無い曲を追加する（端末で消した曲は戻さない）
  - GitHub側で変わった項目を反映する（端末で直した項目は端末を優先）
- 端末のアプリで「＋ 曲を追加」した曲は、その端末にだけ保存される（GitHubには上がらない）。出先でも家でも見たい曲はClaudeに頼んで足す
- 再生ボタン：Androidでは本家リンクをBraveで開く。リンクが無い曲は「曲名 アーティスト 公式」でYouTube検索
