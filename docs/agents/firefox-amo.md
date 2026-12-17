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

AMO の掲載情報の更新は公開依頼時のみ、Edictora の `amo` で行う（手順は vava Skill の Firefox AMO 節）。対象と正本は `%APPDATA%\Edictora\config.json` の `amoAddons` にある `clean-reload` の設定で、公開前に `edictora_amo_diff`（`edictora amo diff --item 'clean-reload'`）で差分を確認する。`push` は下書きがなく即公開されうる。

掲載文の正本は `webstore/store-listing.firefox.{ja,en}.txt`。`■` 見出しと末尾の `=== END ===` は抽出範囲の目印なので形を変えない。スクリーンショットはこの設定の対象外で、AMO Developer Hub から手動でアップロードする。
