# リリースと公開

1. `manifest.json`、`manifest.firefox.json`、`package.json` の `version` を上げてコミット（3ファイルは一致必須。更新は `/vava` 経由）
2. `main` を push してから、同じ commit に軽量タグ `vx.y.z`（`x.y.z` は manifest の version と一致必須）を付けてそのタグだけを push
3. [.github/workflows/publish.yml](../../.github/workflows/publish.yml) が 2 job を並列起動:
   - **publish**（Chrome）: lockfile固定のbuild → ZIP実物verifier → receiptのSHA-256を `scripts/Publish-Cws.ps1` へ渡してアップロードする（申請は `cws-submit.yml`）。
   - **publish-firefox**（AMO）: firefox-build 構築 → `web-ext lint` → 最終XPI検証 → `scripts/Publish-Amo.ps1`
4. タグ名と manifest バージョンの整合性チェックあり（不一致なら fail）。Firefox の初回登録のみ AMO Developer Hub で実施（[firefox-amo.md](firefox-amo.md)）。

## CWS 公開のHTTP境界

`publish.yml` はビルド済みZIPを `scripts/Publish-Cws.ps1`（PowerShell 7）へ渡す。既存のOAuth secrets・publisher/item IDを維持し、ZIPをストリーム送信し、upload成功を確認する（既定の `-Stage All` はその後publishまで行うが、CIは `-Stage Upload` でアップロードだけを行い、申請は `cws-submit.yml` が `-Stage Publish` で行う）。重複・通信断・不明な応答を公開成功として扱わず、ストア状態を確認してから再開する。公開専用npm CLIは使用しない。変更時はHTTP fixtureで成功・版/ID不一致・upload失敗・publish拒否を確認する。

公開workflowはrepository固定のconcurrency groupで直列化する。非同期uploadはAPI v2でdraft版を要求と結び付けられないため停止する。

## CWS のアップロードと申請の分離

`publish.yml` は検証済みZIPを `-Stage Upload` で下書きとしてアップロードするだけで、審査へは申請しない。新ロケールの掲載画像欄はアップロード後でないと Dashboard に出ないため、申請は別workflow `.github/workflows/cws-submit.yml`（手動実行、`-Stage Publish`）で行う。

1. `main` を push してから、同じ commit に軽量タグ `vx.y.z` を付けてそのタグだけを push する（publish.yml がアップロードする）
2. Dashboard（Edictora）でロケール別の掲載画像などを整えて下書き保存する
3. `gh workflow run cws-submit.yml -f version=x.y.z --ref vx.y.z` で申請する

- API v2 は未申請の下書き版を返さないため、下書きの版そのものは確認できない。`cws-submit.yml` は次を満たす場合だけ `:publish` する: 実行 ref が軽量タグ `v<version>`（`main` の祖先）で manifest の版が入力と一致する。`publish.yml` の直近のアップロード成功 run（固定ステップ名 `Chrome Web Store にアップロード（下書き）`。`actions: read` で履歴を参照）が同じ commit で、同じタグから起動している。fetchStatus で item identity・直近アップロード状態・公開/審査中の版を確認できる。
- 同版が申請済み・公開済み（PENDING_REVIEW / STAGED / PUBLISHED / PUBLISHED_TO_TESTERS）なら再送せず成功終了する。別版の審査中、より新しい版の存在、直近アップロードの進行中・失敗、状態不明は申請せず停止する。
- Dashboard で手動アップロードした下書きなど、同じ commit のアップロード成功 run が無い場合は申請されない。その場合は Dashboard から手動で申請する。
- 両workflowは同じ concurrency group で直列化する。申請中は Dashboard の操作を並行しない。

## AMO 公開のHTTP境界

公開workflowは生成した最終XPIを既存の配布物検証へ通し、SHA-256・GUID・versionを `scripts/Publish-Amo.ps1`（PowerShell 7.2 以上）へ渡す。JWT認証・全ページの非公開listed版検査・upload検証・GUIDに対するPUT提出の受付応答まで確認する。XPIの同一snapshotをhash検証と送信に使い、保存UUIDの再利用・重複・不明な受付結果は停止する。upload UUIDはAMO API v5の実形式（ハイフンなし32桁16進）とハイフン付き正規形だけを受け付け、検証URLのパスへ入れるため他の形式は拒否する（`scripts/Publish-Amo.cs`、`scripts/Test-PublishAmo.ps1` が両形式を確認する）。CI成功は審査完了・ストア公開を意味しない。
