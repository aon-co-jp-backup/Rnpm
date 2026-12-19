# Release policy proposal / 公開方針案

AI may detect updates and draft changes. Publishing requires review of provenance, license, integrity, behavioral differences and rollback evidence. Quarantine untrusted artifacts. Do not run upstream lifecycle scripts automatically or expose credentials to builds.

AI の担当は更新検出と変更案の作成までです。公開前に出所、ライセンス、完全性、挙動差、復旧記録を審査します。信頼できない成果物は隔離し、原典のライフサイクルスクリプトを自動実行せず、ビルドに認証情報を渡しません。

VersionLessAPI applies to the shared schema. Preserve package versions and lockfile digests. Run `wgc subgraph check` in CI before subgraph or Protobuf deployment and verify zero usage before removing deprecated fields.

VersionLessAPI の対象は共有スキーマです。パッケージの版とロックファイルのダイジェストは保持します。サブグラフや Protobuf の配備前に CI で `wgc subgraph check` を実行し、非推奨項目は利用ゼロを確認してから削除します。

## Open choice / 未決の選択肢

Rust ports give control over dependencies but require ongoing parity work. Typed JS adapters preserve browser features but introduce a second runtime.

Rust 移植は依存を管理しやすい分、互換性維持に工数がかかります。型付き JS アダプターはブラウザー機能を活用できますが実行環境が増えます。

Keep the current default until the trial in PORTING.md records benefits, costs and a rollback path. / PORTING.md の試行で利点、費用、戻し方を記録するまでは現行の既定値を維持します。

## Automatic updates / 自動更新

Opt-in only. Require provenance, license, digest, compatibility and recovery evidence before applying a patch. Hold on unavailable inference, timeout, malformed output, risk, stale lock or failed tests. Log the candidate, model revision, checks and rollback outcome without prompts or credentials. Never let generated text issue commands, rewrite policy or publish packages. / 自動更新は明示設定が必要です。出所、ライセンス、完全性、互換性、復旧可能性を検証します。推論停止、時間切れ、不正応答、リスク、ロック競合、試験失敗時は現状維持。候補、モデル版、検証と復旧結果だけを記録し、生成文によるコマンド実行、方針変更、公開を許しません。

Production gate: open-easy-web at https://easy-web.tokyo/rnpm only after review. Preserve the base path for assets and navigation. Keep access checks server-side. / 審査後に上記の小文字パスへ配備します。静的資産と画面遷移も同じ基点を使い、認可はサーバーで行います。
