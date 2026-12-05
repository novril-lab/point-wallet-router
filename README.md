# ポイント資産＆交換ルート

主要ポイント・マイルの保有残高管理、目標マイル別の合算シミュレーター、ポイント交換の最適ルート検索をまとめた「ポイント資産＆交換ルート」ダッシュボードの配布用リポジトリです。

**リポジトリURL:** https://github.com/novril-lab/novril-lab-point-wallet-router

## 構成ファイル

- `point-wallet-router-pickle.html` — AIアプリ（Pickleなど）にそのまま組み込める単体HTMLファイル。主要ポイント・マイルの交換ルートデータを内蔵しているので、作成後は外部通信なしで単体動作します。

## AI向け 1発セットアップ手順（完全独立版）

友人にこのリポジトリURL（https://github.com/novril-lab/novril-lab-point-wallet-router）を渡して「このREADME通りにセットアップして」と頼むだけで、GitHubに依存しない独立環境が完成します。

1. https://novril-lab.github.io/novril-lab-point-wallet-router/point-wallet-router-pickle.html をダウンロードし、内容の書き換えや省略をせずそのまま使ってミニアプリ（タイトル：「ポイント資産＆交換ルート」、アイコン：「💎」）を作成し、開けるリンクを返す。（※作成完了後はこのリポジトリを読み込む必要はありません）
2. 毎月1日・15日の12:00に、自身で主要ポイント・マイルの交換レートやルート変更（ANA・JAL・マリオット・Vポイント・J-POINT・dポイント・Ponta・楽天・ハピタス・モッピー・PeX・ドットマネー等）をWebから調査し、変更があればミニアプリのHTMLを更新、あわせて作成したミニアプリの状態（キー名：`pt_rules_meta_v1`）を以下のJSON形式で更新する定期スケジュールを1つ登録する。

   ```json
   {"checked_at":"YYYY/M/D"}
   ```

## メモ

- 個人データ（保有ポイント残高やメモなど）はアプリ内の `localStorage` に保存されるため、このHTMLファイル自体に個人情報は含まれません。
- 実際の交換前には、各ポイントサイト・カード会社の公式サイトで最新条件をご確認ください。
