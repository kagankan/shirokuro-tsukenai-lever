# タスクリスト

## M1: リアルタイム同期（Broadcastのみ）

### 1. プロジェクト初期セットアップ

- [x] 1-1. Vite + React + TypeScript プロジェクト作成（pnpm create vite）
- [x] 1-2. Biome 導入・設定（biome.json）
- [x] 1-3. .gitignore 更新（Viteプロジェクト用）

### 2. Supabase セットアップ

依存: 1-1

- [x] 2-1. Supabaseプロジェクト作成（ダッシュボードで手動）
- [x] 2-2. @supabase/supabase-js インストール
- [x] 2-3. Supabaseクライアント初期化（環境変数から接続情報読み込み）
- [x] 2-4. .env.example 作成（VITE_SUPABASE_URL, VITE_SUPABASE_PUBLISHABLE_KEY）

### 3. データベース構築

依存: 2-1

- [x] 3-1. rooms テーブル作成（id, topic, created_at）
- [x] 3-2. RLS ポリシー設定（全操作許可）

### 4. トップページ

依存: 1-1, 2-3, 3-1

- [x] 4-1. query param による画面分岐の実装（?room= の有無）
- [x] 4-2. トップページUI（アプリ名、「ルームを作成」ボタン）
- [x] 4-3. ルーム作成処理（rooms テーブルに INSERT → ?room={id} に遷移）

### 5. 参加画面

依存: 4-1

- [x] 5-1. 参加画面UI（ニックネーム入力、アイコン選択、「参加する」ボタン）
- [x] 5-2. アイコンプリセットの定義
- [x] 5-3. 参加情報をローカルstate に保持してルーム画面へ遷移

### 6. ルーム画面レイアウト

依存: 5-3

- [x] 6-1. 3エリアレイアウト（お題 / 結果マップ / 自分のレバー）のスケルトン実装

### 7. お題機能

依存: 6-1, 2-3

- [x] 7-1. お題の表示・編集UI
- [x] 7-2. お題の DB 更新（rooms.topic を UPDATE）
- [x] 7-3. お題変更のリアルタイム受信（Postgres Changes で subscribe）

### 8. レバーUIコンポーネント

依存: 6-1

- [x] 8-1. レバーの見た目実装（支点・レバー棒・円弧軌道）
- [x] 8-2. ドラッグ/タッチ操作で値（0〜100）を変更する操作ロジック

### 9. 結果マップコンポーネント

依存: 6-1

- [x] 9-1. アーチ状スケールの描画
- [x] 9-2. アーチ上にアイコン・ニックネーム・数値を配置

### 10. Realtime: Presence（参加者管理）

依存: 5-3, 2-3

- [x] 10-1. ルーム入室時に Presence で track（ニックネーム、アイコン）
- [x] 10-2. 参加者リストの同期（sync/join/leave イベント処理）
- [x] 10-3. 上限人数チェック（8人）

### 11. Realtime: Broadcast（レバー同期）

依存: 8-2, 10-1

- [x] 11-1. レバー操作時に Broadcast で送信（throttle 付き）
- [x] 11-2. 他参加者のレバー値を受信して結果マップに反映

### 12. デプロイ

依存: 全タスク完了後

- [x] 12-1. GitHub Pages 用のビルド設定（vite.config.ts の base 設定）
- [x] 12-2. GitHub Actions ワークフロー作成（pnpm build → deploy）

---

## M2: 後発入室者へのレバー値同期

依存: M1 完了

Broadcast はサーバーに履歴を残さないため、後から入室した参加者は既存メンバーの
最新レバー値を受信できない。これを解決する。

- [x] 13-1. presence の join イベントで既存メンバーが自分の現在値を再 broadcast する

---

## M3: Cloudflare Durable Objects への移行

依存: M2 完了

Supabase 無料プランは一定期間アクセスが無いとプロジェクトが一時停止されるため、
無料で恒久運用できる Cloudflare Workers + Durable Objects に移行する。

- [x] 14-1. Worker + Durable Object（SQLite バックエンド、WebSocket Hibernation）の実装
- [x] 14-2. フロントエンドを WebSocket 接続に置き換え、Supabase 依存を削除
- [x] 14-3. E2E テストを wrangler dev に対して実行できるようにする
- [x] 14-4. Cloudflare へデプロイし、`.env.production` の `VITE_API_URL` を設定（手動）

---

## 改善

- [x] 15-1. ルーム内で自分のニックネーム・アイコンを変更できるようにする（レバー下のボタン → モーダル）
- [x] 15-2. トップを1人用（オフライン）のレバー画面にし、アプリ説明はモーダル、ルーム作成は「みんなで遊ぶ」から進めるようにする
- [x] 15-3. お題をサーバーのストレージに保存せず WebSocket の attachment にだけ持つ（再接続時はクライアントの値で復元）
- [x] 15-4. 文字色のコントラスト比を背景に対して 4.5:1 以上にする（グレー文字・エラー文字）
