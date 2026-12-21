# Family花札（伊藤家 花札大会 Webアプリ）

## ファイル構成
- `index.html` : アプリ本体（UI・3人戦自動交代・ボーナスアップガチャ・過去結果・個人収支）
- `data_2026.js` : 2026年花札大会 Day1〜Day4（全153回戦）のデータ

## ローカル実行方法（VS Code）
1. このフォルダをVS Codeで開きます。
2. `index.html` をブラウザで直接開くか、VS Code拡張機能「Live Server」で起動してください。
   （※ `data_2026.js` は通常の `<script>` 読み込みのため、`file://` のままローカルで動作します）

## GitHub Pages で公開する場合
このフォルダをそのままGitリポジトリにpushし、GitHubの Settings > Pages から公開ブランチを選択するだけで公開できます。
