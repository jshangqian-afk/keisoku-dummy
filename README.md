# keisoku-dummy — GA4イベント計測 検証用ダミーサイト

個人店（飲食店・美容室）向けサイトの本番制作前に、GA4のカスタムイベント計測が
実機で正しく動くことを確認するための1ページ静的サイトです。デザインは検証用の最低限。

## 計測する4イベント

| イベント名 | 発火タイミング | パラメータ |
|---|---|---|
| `tel_click` | 電話ボタンのタップ時 | `store_id` |
| `reserve_click` | 予約リンクのタップ時 | `store_id`, `destination`（`hotpepper` / `tabelog` / `own_form`） |
| `sns_click` | Instagramリンクのタップ時 | `store_id`, `destination`（`instagram`） |
| `coupon_view` | クーポン表示ボタンのタップ時 | `store_id`, `coupon_id`（`c001`） |

外部遷移する予約・SNSリンクは、`event_callback` ＋ タイムアウトのフォールバックで、
遷移してもイベントが確実に送信されるようにしています。

## 使う前にやること（測定IDの設定）

`index.html` の2か所を、GA4で取得した測定ID（`G-XXXXXXXXXX` 形式）に置き換えます。

1. `<script async src="...gtag/js?id=G-XXXXXXXXXX">` の `id=` の部分
2. `const GA_MEASUREMENT_ID = 'G-XXXXXXXXXX';` の値

`STORE_ID`（初期値 `test01`）も同じ場所のJSで1変数として定義しています。
本番流用時はここだけ店舗ごとに変えれば全イベントに反映されます。

## Cloudflare Pages へのデプロイ手順（GitHub連携）

1. このリポジトリを GitHub に push（リポジトリ名: `keisoku-dummy`）
   ```bash
   git remote add origin https://github.com/<ユーザー名>/keisoku-dummy.git
   git branch -M main
   git push -u origin main
   ```
2. Cloudflare ダッシュボード → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
3. `keisoku-dummy` リポジトリを選択
4. ビルド設定:
   - **Framework preset**: `None`
   - **Build command**: （空欄）
   - **Build output directory**: `/`（ルート。ビルド工程なし）
5. **Save and Deploy**
6. 数十秒後に `https://keisoku-dummy.pages.dev`（または割り当てられたサブドメイン）で公開される

## 検証手順

1. デプロイ後の `pages.dev` URL を**スマホ実機**で開く
   - DebugViewで確認する場合は末尾に `?debug=1` を付ける（例: `https://keisoku-dummy.pages.dev/?debug=1`）
2. GA4管理画面で **リアルタイム** レポート、または **管理 → DebugView** を開いておく
3. **電話ボタン**をタップ → `tel_click` が `store_id=test01` 付きで表示されることを確認
4. **予約リンク3種**を順にタップ → `reserve_click` が `destination`（hotpepper / tabelog / own_form）付きで3件表示されることを確認
5. **Instagramリンク**をタップ → `sns_click`（`destination=instagram`）を確認
6. **クーポンボタン**をタップ → `coupon_view`（`coupon_id=c001`）を確認し、クーポン枠がその場で表示されることを確認
7. 4イベントすべて確認できたら検証完了

> DebugView に出すには `?debug=1` を付けたURLでアクセスしてください（`debug_mode: true` が付与されます）。
> リアルタイムレポートは `?debug=1` なしでも数十秒〜で反映されます。

## やらないこと

- 上記4イベント以外の計測（スクロール率、滞在時間など）は実装しない
- Cookie同意バナーはダミー検証では不要（本番時に別途検討）
- デザインの作り込みは不要

## 技術メモ

- 静的HTML/CSS/JSのみ。フレームワーク・ビルド工程なし。単一 `index.html`
- スマホ表示前提のレスポンシブ（最低限）
