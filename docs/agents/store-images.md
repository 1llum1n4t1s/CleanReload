# ストア掲載画像の生成

掲載画像の正本は `webstore/store-assets.json`・`webstore/fixtures/`・`webstore/store-assets.steps.mjs`。生成器 `webstore/vitrina/` は Kagayoi.Support の `clients/chrome-extension/store-assets/` の逐語コピーで、改変しない。

- `bun --bun run generate-screenshots` は `webstore/images/<locale>/screenshot-NN.png` と `tile-*.png` を作る。Windows は release、それ以外は smoke（en のみ・代替板）で、失敗時は exit 1。通常のコード編集では不要。
- `PUPPETEER_SKIP_DOWNLOAD=1` で Chrome for Testing を省略しても撮影できる。キャッシュに無ければインストール済みの Chrome を使い、`PUPPETEER_EXECUTABLE_PATH` の指定が優先される。
- `generate-screenshots` は Windows の release プロファイルで実拡張を読み込み、9 言語×5 枚とタイル 2 種を作る（約 1 分。出力が止まって見えても重複起動せず完了を待つ）。作業物の既定は `%TEMP%\vitrina-CleanReload`（キットの `--work-dir` 既定値）。
- popup・content script が無く、右クリックメニューはブラウザ描画で撮れないため、`webstore/fixtures/context-menu.html` の中立的な再現に `webstore/store-assets.steps.mjs` が `_locales` の文言とアイコンを差し込む。storage 権限が無い拡張への言語書き込みはキットが省く。
- 画像の検証・一覧は `bun webstore/vitrina/vitrina.mjs verify` と `bun webstore/vitrina/vitrina.mjs sheet --sheet-dir <%TEMP% 配下>`。画像文言は `store-assets.json` の `{ "msg": … }`（`_locales` 参照）か 9 言語の直書きで、訳は `Kagayoi.Support/clients/chrome-extension/l10n/glossary.md` に従う。

## Chrome を起動するスクリプト

- **Chrome を起動するスクリプトを足すときはシード必須**: puppeteer.launch・chrome-launcher・Chrome の直接起動は、起動前に user-data-dir の `Local State` へ `{"password_manager":{"os_password_blank":false,"os_password_last_changed":"9223372036854775000"}}` を書く。Windows の Chromium は新規プロファイルごとに空パスワードで LogonUser を呼び（`password_manager_util_win.cc` の `CheckBlankPasswordWithPrefs`）、ログオン失敗（Security 4625）として数えられるため、並列・連続起動で Windows アカウントがロックされる（2026-11-15 実害）。userDataDir 未指定の起動は作らず、`webstore/vitrina/lib/capture.mjs` の `seedChromeProfile`（および一時プロファイルは %TEMP% 配下）と同等の処理を先に呼ぶ。`webstore/vitrina/` は逐語コピーで対策済み。
