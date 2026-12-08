# AGENTS.md

このリポジトリで作業するエージェント向けのコマンド・検証手順・制約。構造と設計判断の正本は [DESIGN.md](DESIGN.md)、利用者向けの説明は [README.md](README.md)。

Clean Reload は、キャッシュを消して再読み込みする Chrome / Firefox 拡張機能（Manifest V3）。

## コマンド

Bun の版は `package.json` の `packageManager` を正本とする。

```bash
bun run deps                     # lock 固定の依存復元（bun install を直接使わない）
bun --bun run generate-icons     # icons/icon.svg → icons/icon-{16,48,128}.png
bun run test:dependencies        # 依存のセキュリティ patch の検証
bun --bun run build              # アイコンとストア画像の生成（通常の編集では不要）
pwsh -NoProfile -File zip.ps1    # clean-reload.zip の生成（Bash は zip.sh）
```

- 汎用のテスト・Lint・フォーマッタの scripts は無い。Firefox 配布前は `bun --bun run web-ext lint --source-dir=firefox-build` を実行する。
- `PUPPETEER_SKIP_DOWNLOAD=1` で Chrome for Testing のダウンロードを省略できる。
- 動作確認は、アイコン生成後に `chrome://extensions/` のデベロッパーモードでリポジトリルートを読み込む（PNG は Git 管理外なので初回は生成必須）。
- PowerShell スクリプトは PowerShell 7 系で実行する。
- 配布 ZIP は `manifest.json`・`_locales/`・`icons/`・`src/` だけを含める。

## 作業別の手順

- 依存・overrides・patch を変更する前に [docs/agents/dependency-management.md](docs/agents/dependency-management.md) を読む。
- ストア画像の生成や Chrome を起動するスクリプトを変更する前に [docs/agents/store-images.md](docs/agents/store-images.md) を読む。Chrome の起動前には `Local State` のシードが必須。
- リリース・公開 workflow を扱う前に [docs/agents/release-process.md](docs/agents/release-process.md) を読む。
- Firefox manifest・AMO 登録・掲載情報を扱う前に [docs/agents/firefox-amo.md](docs/agents/firefox-amo.md) を読む。

## コードの制約

- 処理順序と不変条件は [DESIGN.md](DESIGN.md#重要な不変条件) を保つ。
- API は `api`（`browser ?? chrome`）経由で呼び、browsingData の仕様差は `clearCacheData()` に集約する。
- `file:` と opaque origin はキャッシュ削除をせず、`tabs.reload({bypassCache:true})` だけ実行する。`file:` は origin が `'file://'` になるブラウザがあるため protocol でも判定する。
- Service Worker 登録の削除は `await` し、失敗は警告して再読み込みを続ける。HTTP キャッシュ削除と reload は待たず `.catch()` で記録する。
- 強制スリープは `tabs.query({ active: false, discarded: false })` の結果だけを対象にし、個別失敗で残りを止めない。
- `manifest.json`・`manifest.firefox.json`・`package.json` の version は一致させる。

## 編集先

アイコンの正本は `icons/icon.svg`。`webstore/vitrina/` は共通キットの逐語コピーなので改変しない。`firefox-build/` と `web-ext-artifacts/` は Git 管理しない生成物。
