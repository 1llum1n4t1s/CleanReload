# Firefox AMO 対応

`src/` は Chrome と共有し、`manifest.firefox.json` と background.js のランタイム分岐だけで両対応する。別ソースツリーや strip マーカーは持たない。

## ブラウザ差の説明を保つ

[ブラウザ差](../design/runtime-data-flow.md#ブラウザ差の吸収) を正本とし、Firefox の CacheStorage が残る制約と HTTP キャッシュが全体削除になる挙動を、README と `webstore/store-listing.firefox.{ja,en}.txt` に明示する。ページ注入や広域ホスト権限を追加しない。

## manifest.firefox.json の不変条件

- `background` は `scripts` 配列のみ（Firefox MV3 は `service_worker` 非対応）。`service_worker` キーは書かない。
- `browser_specific_settings.gecko.strict_min_version` は **`142.0`**。`data_collection_permissions` が Firefox 142+ 導入のため、140 等にすると AMO の `KEY_FIREFOX_ANDROID_UNSUPPORTED_BY_MIN_VERSION` 警告が出る。両者を 142 で揃える。
- gecko id は本拡張専用の UUID `{a4a7df25-9281-44f6-9d06-5959599c6473}`（他拡張と共有しない）。
- version は `manifest.json` と `package.json` に一致させる（CI がversionの相互整合とタグ名を照合）。

## 初回 AMO 登録

初回は https://addons.mozilla.org/developers/ の「Submit a New Add-on」から、検証済みFirefox XPIをアップロードして登録する。GUIDは `{a4a7df25-9281-44f6-9d06-5959599c6473}` を維持し、categoriesは `other`、licenseはMITとする。PowerShell publisherは登録済みGUIDへの新version提出専用で、未登録の404では停止する。初回完了後はCIの `publish-firefox` jobが新versionの提出を担う。人手レビューの承認・公開はCI成功と区別する。

## 掲載情報の更新

`--dry-run` は資格情報・ネットワークなしで入力を検証する。このスクリプトはスクリーンショットを更新しないため、AMO Developer Hub から手動アップロードする（`webstore/images/<ロケール>/screenshot-NN.png`）。

リポジトリルートで実行する。AMO 更新は公開依頼時のみ実行し、事前に同じコマンドへ `--dry-run` を付けて入力を確認する。

```powershell
bun "$HOME/.agents/skills/vava/scripts/update-amo-listing.mjs" --slug 'clean-reload' --listing 'ja=webstore/store-listing.firefox.ja.txt' --listing 'en-US=webstore/store-listing.firefox.en.txt' --privacy 'ja=docs/privacy-policy.md' --privacy 'en-US=docs/privacy-policy.en.md' --name 'ja=Clean Reload' --name 'en-US=Clean Reload' --homepage 'https://github.com/1llum1n4t1s/CleanReload' --support-url 'https://github.com/1llum1n4t1s/CleanReload/issues' --category 'other'
```
