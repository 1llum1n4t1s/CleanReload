# 依存関係の管理

`bunfig.toml` の `minimumReleaseAge = 86400` は24時間の公開待機を維持する。例外は `minimumReleaseAgeExcludes`、依存の実行許可は `package.json` の `trustedDependencies` に置く。CI は `scripts/Initialize-BunBuild.ps1 -VersionFile package.json` で同じ実行環境を準備する。

## 復元と監査

依存の固定復元は `bun run deps` を使う。lock欠落・破損を拒否し、`[run] bun=true` 経由で依存のpostinstallまでBunで実行する。Node.jsがあるPCでも通常の `bun install` を直接使う経路へ戻さない。

ローカルでは `bun audit` でlock全体を監査できる。通常のDependabot更新PRは維持し、Dependency validationで検証する。

## overrides と patch

devDependency の `web-ext` 配下の脆弱性のうち、上流の版指定の範囲内で直るものは `bun.lock` の更新で解消し、範囲外のものだけを `package.json` の `overrides` で解消する。拡張機能の配布物には含まれない開発時専用の依存である。範囲内の版が古いまま残る場合は `bun audit fix` で上げる。

overrides は minimatch（11.0.8 以降）・parse5（8.1.1 以降）・css-what（8.1.0 以降）の3つ。minimatch 11 は default export が無いため、ESLint 設定の ESM 経路は @eslint/eslintrc@3.3.7 と @eslint/config-array@0.21.2 の最小 import patch で互換性を保つ。parse5 と css-what は addons-linter の cheerio が使うので、更新時は `web-ext lint` で確認する。

patches/deepmerge@4.3.1.patch は、戻り値への書込みを own データ属性にして __proto__ 経由の prototype 汚染を防ぐ。元の指摘 CVE-2026-93753（GHSA-gcqx-w48m-w2h4）は 2026-11-16 に撤回され、bun audit の警告も出ない。bun run test:dependencies で web-ext → addons-linter の実解決先の攻撃入力と通常 API を検証する。Bun 標準の patchedDependencies で適用し、deepmerge を更新するときは patch の要否を再確認する。

patch 対象のパッケージを更新するときは、上流の import と patch の要否を確認する。
