# Clean Reload 設計

システム構造と設計判断の正本です。作業手順は [AGENTS.md](AGENTS.md)、利用者向けの説明は [README.md](README.md) を参照してください。

## 目的と範囲

Clean Reload は Chrome / Firefox 向け Manifest V3 拡張機能です。利用者の明示操作に応じて、単一タブまたは全タブのキャッシュを消去して再読み込みし、非アクティブなタブをメモリから破棄します。ページへのコード注入、利用者データの保存、外部送信は行いません。

案内ページ（LP）は持ちません。プライバシーポリシーは `https://privacy.kagayoi.com/cleanreload`（編集元は `../vps-web/lp/privacy/`）で公開し、拡張機能の実行には関与しません。

## 主要コンポーネントと境界

| コンポーネント | 責務と境界 |
| --- | --- |
| `manifest.json` | Chrome 用定義。background を `service_worker` で起動 |
| `manifest.firefox.json` | Firefox 142 以降用定義。background を `scripts` 配列で起動 |
| `src/background/background.js` | Action、右クリックメニュー、キャッシュ削除、再読み込み、タブ破棄。popup と Content Script は持たない |
| `src/shared/ui-localizer.js`、`_locales/` | 9言語のメニュー・名称の文言 |
| `icons/`、`scripts/` | SVG 正本からの PNG 生成、配布物の検証・公開 |
| `webstore/`、`docs/` | 掲載文・掲載画像・プライバシーポリシー・開発文書。配布物に含めない |
| `.github/workflows/` | 版タグで CWS への下書きアップロードと AMO 提出を独立実行。CWS の申請は手動の別 workflow |

## データフロー

操作ごとの処理順序と Chrome / Firefox の差は [実行時のデータフローとブラウザ差](docs/design/runtime-data-flow.md) に記載しています。共通の流れは、対象 URL の判定、Service Worker 登録などの削除、キャッシュを迂回する再読み込みです。

## 重要な不変条件

- 両 manifest・`package.json`・版タグ `vx.y.z` の version は一致させる。
- Firefox manifest は `background.scripts` のみを使い、Gecko ID `{a4a7df25-9281-44f6-9d06-5959599c6473}` と最小版 142.0 を維持する。
- `BLOCKED_PROTOCOLS` のページと、URL が無い・解析できないページはクリーンリロードしない。
- Service Worker 登録の削除は再読み込みより先に await し、古い Service Worker が fetch を横取りする競合を避ける。
- 配布 ZIP は `manifest.json`、`_locales/`、`icons/`、`src/` だけを含む。

## 採用済みの設計判断

- **単一ソースの両対応:** 仕様差を一つの関数へ閉じ込め重複を避ける。一方、Firefox では HTTP キャッシュを origin 単位に限定できない。
- **popup を持たない即時操作:** Action クリックで直ちに実行する。操作は短いが確認画面はない。
- **削除失敗時も再読み込みを継続:** `bypassCache` が HTTP キャッシュを回避するため削除完了は待たない。Service Worker 削除の失敗時は古い応答を防げない。
- **タブ破棄の採用:** ブラウザ設定を変えず `tabs.discard()` でメモリを解放する。アクティブタブは残る。
- **ストア公開の独立ジョブ:** 一方のストア障害が他方の提出を妨げない。
- **CWS のアップロードと申請の分離:** 新ロケールの画像欄はアップロード後に現れるため、掲載情報を整えてから申請する。手動の工程が増える。
